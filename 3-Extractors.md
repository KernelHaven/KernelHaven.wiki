<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

The following sections introduce some commonly used extractor plug-ins for KernelHaven. They mostly focus on extracting data from the Linux Kernel and similar product lines. The extractors are related to one of the three extraction pipelines:
* [Variability Model Extractors](Variability-Model-Extractors)

### 3.2 KbuildMinerExtractor

A build model extractor for Kconfig product lines based on the KbuildMiner tool.

**Capabilities**

This extractor finds conditional compilation settings in the Kbuild files (```Kbuild*```, ```Makefile*```) of the Linux Kernel.

**Usage**

Set ```build.extractor.class``` to ```net.ssehub.kernel_haven.kbuildminer.KbuildMinerExtractor``` in the KernelHaven properties.

**Dependencies**

None.

**Configuration**

In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```build.extracator.top_folders```: Comma-separated list of top-folders to analyze in the product line. By default, this is generated for the Linux Kernel from the ```arch``` setting as follows: ```arch/<arch>,block,crypto,drivers,firmware,fs,init,ipc,kernel,lib,mm,net,security,sound```

### 3.3 UndertakerExtractor
A code model extractor for #ifdefs based on the Undertaker tool.

**Capabilities**

This extractor finds ```#ifdef``` (and similar) blocks in source files (*.c, *.h, *.S) and extracts the hierarchical condition structure.

**Usage**

Set ```code.extractor.class``` to ```net.ssehub.kernel_haven.undertaker.UndertakerExtractor``` in the KernelHaven properties.

**Dependencies**

- Only runs on a Linux operating system.

**Configuration**

In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```code.extractor.hang_timeout```: Undertaker has a bug where it hangs forever on some few files of the Linux Kernel. This setting defines a timeout in milliseconds until the undertaker executable is forcibly terminated. The default value is 20000.

### 3.4 TypeChefExtractor
A code model extractor for C code based on the TypeChef tool.

**Capabilities**

This extractor extracts a variability-aware abstract syntax tree (AST) from C code files (*.c) and considers preprocessor macros.

**Usage**

Set ```code.extractor.class``` to ```net.ssehub.kernel_haven.typechef.TypechefExtractor``` in the KernelHaven properties.

**Dependencies**

- The CnfUtils plugin.

**Configuration**

TODO
