<!-- WIKIDOC PDFONLY
<h2 style="page-break-before: always;">3.3 Code Model Extractors</h2>
WIKIDOC PDFONLY -->

This kind of extractors is intended to extract information from various code artifacts containing annotated variability. For instance, this may be:
* Extraction of preprocessor blocks
* Annotated Abstract Syntax Tree (AST) containing variability information
* Abstract Syntax Tree (AST) containing preprocessor blocks

The extractors are loaded with the mandatory parameter: ```code.extractor.class = <class name>```.

Below, we list commonly used variability extractors and their capabilities as well how to configure them.

### 3.3.1 EmptyCodeModelExtractor
Does not axtract anything, required to disable parsing of code files (disables code model pipeline).

**Usage**
Requires the following configuration in the KernelHaven properties:

```code.extractor.class = net.ssehub.kernel_haven.code_model.EmptyCodeModelExtractor```

### 3.3.2 UndertakerExtractor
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

### 3.3.3 TypeChefExtractor
A code model extractor for C code based on the TypeChef tool.

**Capabilities**

This extractor extracts a variability-aware abstract syntax tree (AST) from C code files (*.c) and considers preprocessor macros.

**Usage**

Set ```code.extractor.class``` to ```net.ssehub.kernel_haven.typechef.TypechefExtractor``` in the KernelHaven properties.

**Dependencies**

- The CnfUtils plugin.

**Configuration**

TODO

### 3.3.4 srcMLExtractor
A code model extractor for C code based on the [srcML](https://www.srcml.org/).

**Capabilities**

Extracts an AST containing C-code, but also C-preprocessor statements. The most fine grained entity is a single line statement, that means that expressions are not further parsed in AST elements.

**Usage**

Requires the following configuration in the KernelHaven properties:

```code.extractor.class = net.ssehub.kernel_haven.srcml.SrcMLExtractor```

**Dependencies**
* Runs on Windows 64 Bit, Linux 64 Bit, and MacOS El Capitan or later
* [srcMLExtractor](https://jenkins.sse.uni-hildesheim.de/job/KernelHaven_SrcMlExtractor/lastSuccessfulBuild/artifact/build/jar/SrcMLExtractor_withsource.jar) installed in plug-ins folder

### 3.3.5 CodeBlockExtractor
A code model extractor for #ifdefs , which works similar as the UndertakerExtractor.

**Capabilities**

This extractor finds ```#ifdef``` (and similar) blocks in source files (*.c, *.h, *.S) and extracts the hierarchical condition structure.


**Usage**

Requires the following configuration in the KernelHaven properties:

```code.extractor.class = net.ssehub.kernel_haven.block_extractor.CodeBlockExtractor```

**Dependencies**

* Platform independent: Runs on all OS
* [CodeBlockExtractor](https://jenkins.sse.uni-hildesheim.de/view/KernelHaven/job/KernelHaven_CodeBlockExtractor/lastSuccessfulBuild/artifact/build/jar/CodeBlockExtractor_withsource.jar) installed in plug-ins folder