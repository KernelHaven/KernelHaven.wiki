<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

KernelHaven offers a generic infrastructure for performing different analyses on product lines. The architecture is shown in the figure below. The variability information from the product line is extracted via extractors. This is split into three pipelines: source code, build system and variability model. Each pipeline has an extractor that reads the necessary data from the product line, and a model in which the data is represented. Depending on the product line being analyzed, different extractors are used. This allows the infrastructure to adapt to different product lines, while still having a common data representation in the models.

KernelHaven has a plug-in system for easy replacement of extractors and analyses. Each plug-in is a Jar file placed in a central plugins folder. Based on the user configuration for an execution, different Java classes are instantiated at runtime, which serve as the extractors and analysis.

![Architecture-Overview.png](./media/Architecture-Overview.png)
