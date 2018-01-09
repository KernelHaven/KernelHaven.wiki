<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

The following sections introduce some commonly used analysis plug-ins for KernelHaven. They mostly focus on the Linux Kernel and similar product lines.

### U4.1 UnDeadAnalyzer

Analysis for finding dead code and unused variability variables.

#### U4.1.1 Capabilities
Contains two analyzes:
1.	Dead code block detection: Detects code blocks in source files that can never be selected.
2.	Missing variability variables detection: Detects Kconfig (```CONFIG_```) variables, which are either defined but not used or used but not defined.

#### U4.1.2 Usage
Set ```analysis.class``` to ```net.ssehub.kernel_haven.default_analyses.DeadCodeAnalysis``` or ```net.ssehub.kernel_haven.default_analyses.MissingAnalysis``` in the KernelHaven properties.

#### U4.1.3 Dependencies
- The CnfUtils plugin.

#### U4.1.4 Configuration
In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```analysis.missing.type```: Sets the type of missing analysis. ```D``` for "defined but not used", ```U``` for “used but not defined”.  Not case sensitive. Default is ```D```.

### U4.2 FeatureEffectAnalysis
Analysis for calculating feature effects.

#### U4.2.1 Capabilities
Contains two analyzes:
1.	PcFinder: Finds all presence conditions for variability variables in the source code.
2.	FeatureEffectFinder: Calculates feature effects for variability variables.

#### U4.2.2 Usage
Set analysis.class to net.ssehub.kernel_haven.feature_effects.PcFinder or net.ssehub.kernel_haven.feature_effects.FeatureEffectFinder in the KernelHaven properties.

#### U4.2.3 Dependencies
None.

#### U4.2.4 Configuration
In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```analysis.relevant_variables```: A Java regular expression to decide which variables are relevant variability variables. Default is ```.*``` (match all). Example: ```CONFIG_.*``` (all variables that start with ```CONFIG_```).

