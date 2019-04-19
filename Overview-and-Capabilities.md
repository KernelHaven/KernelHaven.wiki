<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

The following list contains a rough overview of the capabilities of KernelHaven.

### Basics

#### Extractors

There are 3 models for representing parts of software product lines

* A model for representing **source code**: Each source code file in the analyzed product line is represented by an instance of [`SourceFile`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/code_model/SourceFile.java). Inside the `SourceFile` there is a hierarchy of [`CodeElement`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/code_model/CodeElement.java)s. These can either be [`SyntaxElement`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/code_model/SyntaxElement.java)s (this models a complete AST of the source file), or [`CodeBlock`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/code_model/CodeBlock.java)s (this models only conditional compilation blocks). This model is extendable, i.e. if needed, different implementations of `CodeElement` can be created.
* A model representing the **variability model** of the analyzed product line: The variability model is represented by a single instance of [`VariabilityModel`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/variability_model/VariabilityModel.java). Inside of the `VariabilityModel`, there is a set of [`VariabilityVariable`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/variability_model/VariabilityVariable.java)s (this is extendable, i.e. if needed, new classes inheriting from `VariabilityVariable` can be used here). Inside the `VariabilityModel` there is also a reference to a file containing the constraint model of the variability model. In practice, this is often a DIMACs model.
* A model representing the **build model** of the anaylzed product line: The presence conditions for the source code files are stored in a single instance of [`BuildModel`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/build_model/BuildModel.java). This is basically just a mapping of File Path -> Presence Condition. This model is not extendable.

For each of the three models described above, there is an extraction pipeline. Each of these extractor pipelines consists of a single extractor and a provider. The provider is fixed and serves as an interface to provide the result to the analysis component. The extractor is exchangeable via the user configuration. Its task is to create a model from the given software product line files. E.g., the [`KconfigReaderExtractor`](https://github.com/KernelHaven/KconfigReaderExtractor) can be used as a variability model extractor for the Linux Kernel. It reads the Kconfig files in the Linux source tree, creates a `VariabilityModel` based and passes it to the `VariabilityModelProvider`. The extractors for the Build and Variability Model can create exactly one instance of `BuildModel` or `VariabilityModel` (respectively), while the Code Model extractor can create a list of multiple `SourceFile`s.

#### Analysis

The analysis component inherits from [`AbstractAnalysis`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/analysis/AbstractAnalysis.java). It basically consists of a single `run()` method that is called after everything is set up. It has access to the three providers: the analysis can tell the providers to start the extraction (the providers then start the extractors) and query the resulting models (the providers block until the models are available). The analysis can start the extraction of a single model multiple times (not in parallel) and change the configuration between the executions.

In practice, however, this generic "just call a single analysis method and let the analysis handle everything itself" approach is not ideal. It leads to a lot of code duplication in the different analyzes (e.g. almost all analyzes start the three extractors exactly once). It also makes re-using (parts of) analyzes hard, since each analysis does its own output writing. For these reasons, a **pipeline structure** was added as an alternative for implementing `AbstractAnalysis`.

In a [`PipelineAnalysis`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/analysis/PipelineAnalysis.java) there are multiple [`AnalysisComponent`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/analysis/AnalysisComponent.java)s linked together into a pipeline (i.e. the output of some components are the input to other components). Each of these analysis components does a single analysis step (e.g. [calculating feature effects](https://github.com/KernelHaven/FeatureEffectAnalysis/blob/master/src/net/ssehub/kernel_haven/fe_analysis/fes/FeatureEffectFinder.java)). The basic analysis components (e.g. collecting presence conditions) serve as the input for more high level components. The output of the last component in the pipeline will automatically be written as a CSV file; this is the result of the analysis.

An example pipeline for finding configuration mismatches could look like this:
1. The output of the Build and Code Extractors go into the [`PcFinder`](https://github.com/KernelHaven/FeatureEffectAnalysis/blob/master/src/net/ssehub/kernel_haven/fe_analysis/pcs/PcFinder.java) component
2. The output of the `PcFinder` goes into the [`FeatureEffectFinder`](https://github.com/KernelHaven/FeatureEffectAnalysis/blob/master/src/net/ssehub/kernel_haven/fe_analysis/fes/FeatureEffectFinder.java)
3. The output of the Variability Extractor and the `FeatureEffectFinder` go into the [`ConfigMismatchDetector`](https://github.com/KernelHaven/ConfigurationMismatchAnalysis/blob/master/src/net/ssehub/kernel_haven/config_mismatches/ConfigMismatchDetector.java)
4. The output of the `ConfigMismatchDetector` is written into a CSV file; this is the result of the analysis.

Such an analysis pipeline can be configured in two ways:
1. The user defines it in the properties file (via a small DSL):
```Ini
analysis.class = net.ssehub.kernel_haven.analysis.ConfiguredPipelineAnalysis
analysis.pipeline = \
    net.ssehub.kernel_haven.config_mismatches.ConfigMismatchDetector( \
        vmComponent(), \
        net.ssehub.kernel_haven.fe_analysis.fes.FeatureEffectFinder( \
            net.ssehub.kernel_haven.fe_analysis.pcs.PcFinder( \
                cmComponent(), \
                bmComponent() \
            ) \
        ) \
    )
```
2. An analysis inherits from [`PipelineAnalysis`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/analysis/PipelineAnalysis.java) and defines the pipeline in the `createPipeline()` method:
```Java
protected AnalysisComponent<?> createPipeline() throws SetUpException {
    return new ConfigMismatchDetector(config,
            getVmComponent(),
            new FeatureEffectFinder(config,
                    new PcFinder(config,
                            getCmComponent(),
                            getBmComponent()
                    )
            )
    );
}
```

TODO: Document [`SplitComponent`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/analysis/SplitComponent.java)

#### Configuration

KernelHaven is configured by a single properties file. This configuration is represented by an instance of [`Configuration`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/config/Configuration.java). New [`Setting`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/config/Setting.java)s can be registered to this `Configuration`. When they are registered, the user supplied value is read and checked (a `SetUpException` is thrown if e.g. a mandatory `Setting` is missing). After a `Setting` is registered, its value can be retrieved from the configuration. This is properly typed using generics defined by the `Setting`. Refer to [`DefaultSettings`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/config/DefaultSettings.java) for example `Setting`s used by the main infrastructure.

Plugins that want to add a new setting usually define a `public static final Setting` constant. They then register this setting in the initialization phase (e.g. the constructor of an extractor) to the `Configuration`. After that, the value can be retrieved from the configuration via the `Setting` constant.

The [`SettingDocumentationGenerator`](https://github.com/KernelHaven/SettingDocumentationGenerator) uses reflection to collect all `Setting` constants in a given set of plugins. It automatically creates a documentation file based on the information stored in the `Setting` instance. This structure has the benefit, that the documentation for each setting is in the code; there is no need for an external, manually updated resource documenting the available settings. For example, [`config_template.properties`](https://github.com/KernelHaven/KernelHaven/blob/master/config_template.properties) is generated like that.

### Utilities

#### I/O

KernelHaven has utility classes for reading an writing CSV files. The plugin [IOUtils](https://github.com/KernelHaven/IOUtils) adds support for Excel workbooks. The relevant interfaces are:
* [`ITableReader`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/ITableReader.java) for reading (implemented by [`CsvReader`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/csv/CsvReader.java)).
* [`ITableWriter`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/ITableWriter.java) for writing (implemented by [`CsvWriter`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/csv/CsvWriter.java)).
* [`ITableCollection`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/ITableWriter.java) for handling a collection of tables (e.g. an Excel workbook) (implemented by [`CsvFileCollection`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/csv/CsvFileCollection.java), [`CsvFileSet`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/csv/CsvFileSet.java) and [`ExcelBook`](https://github.com/KernelHaven/IOUtils/blob/master/src/net/ssehub/kernel_haven/io/excel/ExcelBook.java)). An `ITableCollection` can be used to get readers for existing tables and writers for creating new or overwriting old tables. For Excel workbooks, you always have to use the `ITableCollection`, since single sheets can not exist stand-alone.

CSV and Excel files can be read and written without the need to differentiate between the two formats. Use [`TableCollectionReaderFactory`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/TableCollectionReaderFactory.java) and [`TableCollectionWriterFactory`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/io/TableCollectionWriterFactory.java) for this. They both work by selecting the proper implementations based on the file suffix (i.e. `.csv` for CSV files, `.xls` or `.xlsx` for Excel sheets) and offer the ability to register new handlers for file suffixes. By default, they only contain handlers for CSV. However, if the IOUtils plugin is present, then it automatically registers itself (see "Plugin Initialization" below) to the factories.

* `TableCollectionReaderFactory` can open a single Excel workbook or CSV file. It should only be used for reading, because a single CSV file can not be extended by more tables.
* `TableCollectionWriterFactory` creates a new Excel workbook, or a CSV file collection with a common base name (`CsvFileCollection`). This should be used if multiple tables are written. The tables will appear as sheets in the Excel workbook, or as a collection of CSV files with a common base name.

#### Boolean Formulas

Sub-classes of [`Formula`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/logic/Formula.java) can be used to create Boolean formulas. There are
* Conjunction
* Disjunction
* Negation
* Variable
* True
* False

The `toString()` method of `Formula` creates a C-style string representation. To parse a string into a Formula, the [`Parser`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/logic/parser/Parser.java) class can be used. It requires a [`Grammar`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/logic/parser/Grammar.java) that defines the format of the string to parse. The [`CStyleBooleanGrammar`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/logic/parser/CStyleBooleanGrammar.java) is compatible with `Formula.toString()`.

The [`IFormulaVisitor`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/logic/IFormulaVisitor.java) and [`IVoidFormulaVisitor`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/logic/IVoidFormulaVisitor.java) are visitors for `Formula`s. `IFormulaVisitor` may return values in their `visit()` methods, while `IVoidFormulaVisitor` cannot.

The [CnfUtils plugin](https://github.com/KernelHaven/CnfUtils) contains more utilities for Boolean formulas. For example, [`LogicUtils.simplify()`](https://github.com/KernelHaven/CnfUtils/blob/master/src/net/ssehub/kernel_haven/logic_utils/LogicUtils.java) can be used to simplify a Boolean formula. The main infrastructure has [`FormulaSimplifier.simplify()`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/logic/FormulaSimplifier.java), which by default does nothing. However, if CnfUtils is loaded, it automatically registers itself (see "Plugin Initialization" below) to `FormulaSimplifier`; this means that any subsequent calls to `FormulaSimplifier.simplify()` will use `LogicUtils.simplify()`. Thus, anyone can use `FormulaSimplifier.simplify()` without a dependency on CnfUtils, and it will simplify the formulas if the CnfUtils jar is present.

The [`IFormulaToCnfConverter`](https://github.com/KernelHaven/CnfUtils/blob/master/src/net/ssehub/kernel_haven/cnf/IFormulaToCnfConverter.java) of CnfUtils can be used to convert a Boolean formula to CNF (see also [`FormulaToCnfConverterFactory`](https://github.com/KernelHaven/CnfUtils/blob/master/src/net/ssehub/kernel_haven/cnf/FormulaToCnfConverterFactory.java)); an `ISatSolver` can be used to solve this CNF (see [`SatSolverFactory`](https://github.com/KernelHaven/CnfUtils/blob/master/src/net/ssehub/kernel_haven/cnf/SatSolverFactory.java)).

#### Plugin Initialization

Some plugins may want to initialize themselves, for example to register handlers for certain file types. KernelHaven has a mechanism to implement this: plugins can specify `loadClasses.txt` files. These files have to be accessible to the class loader (just place them together with the class files in the jar). After all plugins are loaded, the infrastructure uses the [`StaticClassLoader`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/util/StaticClassLoader.java) to search for these files and load all classes specified in them.

The `loadClasses.txt` files contain one fully qualified class name per line. Empty lines (ignoring whitespace characters) and lines starting with a # are ignored. An example file could look like this:
```
# This file specifies that the KernelHaven infrastructure should load the
# following classes and execute their static initialize method.

some.package.Class1
some.other.package.Class2
```

Each of these classes is loaded via `Class.forName()`. This means, that the static block of that class is executed. Additionally, the `public static void initialize(@NonNull Configuration config)` method of this class is called with the KernelHaven configuration. If no such method exists, a warning is printed to the log file. For robustness reasons, all classes initialized this way should be able to handle the case that the `initialize` method is called multiple times (for example, this can happen in test cases).

### Miscellaneous

#### Preparation

Some product lines need a preparation step before an analysis can be executed. For this reason, it is possible to run an (or multiple) instance of [`IPreperation`](https://github.com/KernelHaven/KernelHaven/blob/master/src/net/ssehub/kernel_haven/IPreparation.java) before the analysis starts. The `run()` method of this is called after the extractors have been instantiated, but before the analysis is instantiated.

For example, the [`NonBooleanPreparation`](https://github.com/KernelHaven/NonBooleanUtils/blob/master/src/net/ssehub/kernel_haven/non_boolean/NonBooleanPreperation.java) copies the complete source tree of the product line and does some replacements in the source files. It then overwrites the `source_tree` setting of the Code Extractor so that it runs on the copied source files.
