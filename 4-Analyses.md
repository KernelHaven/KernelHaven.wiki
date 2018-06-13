<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

The following sections introduce some commonly used analysis plug-ins for KernelHaven. They mostly focus on the Linux Kernel and similar product lines.

### 4.1 UnDeadAnalyzer

Analysis for finding dead code and unused variability variables.

**Capabilities**

Contains two analyzes:
1.	Dead code block detection: Detects code blocks in source files that can never be selected.
2.	Missing variability variables detection: Detects Kconfig (```CONFIG_```) variables, which are either defined but not used or used but not defined.

**Usage**

Set ```analysis.class``` to ```net.ssehub.kernel_haven.default_analyses.DeadCodeAnalysis``` or ```net.ssehub.kernel_haven.default_analyses.MissingAnalysis``` in the KernelHaven properties.

**Dependencies**

- The CnfUtils plugin.

**Configuration**

In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```analysis.missing.type```: Sets the type of missing analysis. ```D``` for "defined but not used", ```U``` for “used but not defined”.  Not case sensitive. Default is ```D```.

### 4.2 FeatureEffectAnalysis
Analysis for calculating feature effects.

**Capabilities**

Contains two analyzes:
1.	PcFinder: Finds all presence conditions for variability variables in the source code.
2.	FeatureEffectFinder: Calculates feature effects for variability variables.

**Usage**

Set analysis.class to net.ssehub.kernel_haven.feature_effects.PcFinder or net.ssehub.kernel_haven.feature_effects.FeatureEffectFinder in the KernelHaven properties.

**Dependencies**

None.

**Configuration**

In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```analysis.relevant_variables```: A Java regular expression to decide which variables are relevant variability variables. Default is ```.*``` (match all). Example: ```CONFIG_.*``` (all variables that start with ```CONFIG_```).

### 4.3 ProblemSolutionSpaceMapperAnalysis
Analysis for identifying relations between problem and solution space artifacts.

**Capabilities**

The Problem-Solution-Space (PSS) Mapper is an analysis plug-in, which identifies relations between artifacts in the problem space and the solution space of a Software Product Line (SPL). In particular, it creates a mapping between features defined in the variability model (problem space) and the build rules and code elements (solution space) they control. Control structures, like runtime if- or preprocessor #ifdef-statements with conditions referencing features of the variability model, typically realize this control over build rules and code elements. Hence, the plug-in provides the mapping in terms of a list of key-value-pairs, which define a relation between a feature (key) and the (set of) entire code files (via build rules) and particular code elements it controls (value). Further, an additional attribute extends each feature in the mapping by a state. This state defines the type of relation of the respective feature, which can be one of those listed in the following table:

Feature State | Description
------------- | -----------
USED | Defines a feature as being defined in the variability model and referenced in at least one code or build artefact.
UNMAPPED | Defines a feature as being defined in the variability model and used there as part of constraints, but not referenced in any code or build artifacts. While this means that there is no mapping, we keep such features in the mapping for the sake of understandability, .e.g., to distinguish whether a feature is only unused for the mapping but used in the variability (state UNMAPPED) or unused entirely (state UNUSED).
UNUSED | Defines a feature as being defined in the variability model, but neither used there as part of constraints nor referenced in any code or build artifact.
UNDEFINED | Defines a “feature” as not being defined in the variability model, but referenced in at least one code or build artifact. As this element is not defined in the variability model, but follows the same naming convention as features, we assume that this element also represents a feature, which is currently missing in the variability model.

**Usage**

Set the following values for the KernelHaven properties:
```
analysis.class = net.ssehub.kernel_haven.analysis.ConfiguredPipelineAnalysis
analysis.pipeline = net.ssehub.kernel_haven.pss_mapper.ProblemSolutionSpaceMapper(cmComponent(), bmComponent(), vmComponent())
analysis.output.type = xlsx
analysis.pss_mapper.variable_regex = CONFIG_.*
```

**Dependencies**

None.

**Configuration**

In addition to the default ones, this analysis has the following configuration options in the KernelHaven properties:
```analysis.pss_mapper.variable_regex```: A Java regular expression to identify variables in build and code artifacts as representing features of the variability model. Example: ```analysis.pss_mapper.variable_regex = CONFIG_.*``` identifies each variable in build and code artifacts starting with "CONFIG_" as a feature of the variability model.

### 4.4 ProblemSolutionSpaceDivergenceDetectorAnalysis
Analysis for identifying unintended divergences between problem and solution space artifacts.

**Capabilities**

The Problem-Solution-Space (PSS) Divergence Detector is an analysis plug-in, which identifies unintended divergences between artifacts in the problem space and the solution space of a Software Product Line (SPL). This identification is based on a problem-solution-space mapping as provided by the [Problem-Solution-Space Mapper](https://github.com/KernelHaven/ProblemSolutionSpaceMapperAnalysis). Please refer to the website of that plug-in for more information on the provided mapping.

The PSS Divergence Detector identifies the following types of divergences:
1. Detection of single-mapping divergences, which result from the information of a single key-value-pair of a problem-solution-space mapping. Therefore the plug-in checks the information of each feature in the mapping, e.g., whether its state is either UNUSED or UNDEFINED. If it detects a feature with one of these states, it creates a new divergence information object and adds all features (or similarly named variables), source files, and code elements of the key-value-pair, which are involved in that divergence.
2. Detection of multi-mapping divergences, which result from combining the information of two or more key-value-pairs. This is future work.

**Usage**

Set the following values for the KernelHaven properties:
```
analysis.class = net.ssehub.kernel_haven.analysis.ConfiguredPipelineAnalysis
analysis.pipeline = net.ssehub.kernel_haven.pss_divergence_detector.ProblemSolutionSpaceDivergenceDetector(net.ssehub.kernel_haven.pss_mapper.ProblemSolutionSpaceMapper(cmComponent(), bmComponent(), vmComponent()))
analysis.output.intermediate_results = ProblemSolutionSpaceMapper
analysis.output.type = xlsx
analysis.pss_mapper.variable_regex = CONFIG_.*
```

**Dependencies**

- The ProblemSolutionSpaceMapperAnalysis plug-in.

**Configuration**

There are no special configuration options for this analysis. However, the required ProblemSolutionSpaceMapperAnalysis plug-in requires a particualr configuration option.

### 4.5 ProblemSolutionSpaceDivergenceCorrectorAnalysis
Analysis for providing (proposals for) corrections for unintended divergences between problem and solution space artifacts.

**Capabilities**

The Problem-Solution-Space (PSS) Divergence Corrector is an analysis plug-in, which provides (proposals for) corrections of unintended divergences between artifacts in the problem space and the solution space of a Software Product Line (SPL). This identification is based on a set of identified divergences as provided by the [Problem-Solution-Space Divergence Detector](https://github.com/KernelHaven/ProblemSolutionSpaceDivergenceDetectorAnalysis). Please refer to the website of that plug-in for more information on the provided divergences.

Currently, there exists a direct mapping between detected divergences and possible corrections based on the type of the divergence. For example, for the Undefined-Variable-Divergence the Undefined-Variable-Correction exists, which will be created for each divergence of this type. In general, this plug-in constructs the corrections based on the information of the divergence information objects provided by the [Problem-Solution-Space Divergence Detector](https://github.com/KernelHaven/ProblemSolutionSpaceDivergenceDetectorAnalysis). Hence, the current proposals for corrections are automatically customized to provide a rather precise description of how and where to apply changes that will correct the divergence. Fully automated corrections of divergences are future work.

**Usage**

Set the following values for the KernelHaven properties:
```
analysis.class = net.ssehub.kernel_haven.analysis.ConfiguredPipelineAnalysis
analysis.pipeline = net.ssehub.kernel_haven.pss_divergence_corrector.ProblemSolutionSpaceDivergenceCorrector(net.ssehub.kernel_haven.pss_divergence_detector.ProblemSolutionSpaceDivergenceDetector(net.ssehub.kernel_haven.pss_mapper.ProblemSolutionSpaceMapper(cmComponent(), bmComponent(), vmComponent())))
analysis.output.intermediate_results = ProblemSolutionSpaceDivergenceDetector, ProblemSolutionSpaceMapper
analysis.output.type = xlsx
analysis.pss_mapper.variable_regex = CONFIG_.*
```

**Dependencies**

- The ProblemSolutionSpaceDivergenceDetectorAnalysis plug-in and, hence,
- The ProblemSolutionSpaceMapperAnalysis plug-in

**Configuration**

There are no special configuration options for this analysis. However, the required ProblemSolutionSpaceMapperAnalysis plug-in requires a particualr configuration option.