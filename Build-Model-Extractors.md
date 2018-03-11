<!-- WIKIDOC PDFONLY
<h2>3.2 Build Model Extractors</h2>
WIKIDOC PDFONLY -->

This kind of extractors is intended to extract information about the conditional compilation of code files.

The extractors are loaded with the mandatory parameter: ```build.extractor.class = <class name>```.

Below, we list commonly used build model extractors and their capabilities as well how to configure them.

### 3.2.1 EmptyBuildModelExtractor
Does not axtract anything, required to disable build model pipeline.

**Usage**
Requires the following configuration in the KernelHaven properties:

```build.extractor.class = net.ssehub.kernel_haven.build_model.EmptyBuildModelExtractor```

### 3.2.2 KbuildMinerExtractor
A build model extractor for Kbuild-based product lines based on the KbuildMiner tool. This extractor is provided by the [KbuildMinerExtractor](https://jenkins.sse.uni-hildesheim.de/job/KernelHaven_KbuildMinerExtractor/lastSuccessfulBuild/artifact/build/jar/KbuildminerExtractor_withsource.jar) extension.

**Capabilities**
This extractor finds conditional compilation settings in the Kbuild files (```Kbuild*```, ```Makefile*```) of the Linux Kernel.

**Usage**
Requires the following configuration in the KernelHaven properties:

```build.extractor.class = net.ssehub.kernel_haven.kbuildminer.KbuildMinerExtractor```

**Dependencies**
* [KbuildMinerExtractor](https://jenkins.sse.uni-hildesheim.de/job/KernelHaven_KbuildMinerExtractor/lastSuccessfulBuild/artifact/build/jar/KbuildminerExtractor_withsource.jar) installed in plug-ins folder

**Configuration**

In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```build.extracator.top_folders```: Comma-separated list of top-folders to analyze in the product line. By default, this is generated for the Linux Kernel from the ```arch``` setting as follows: ```arch/<arch>,block,crypto,drivers,firmware,fs,init,ipc,kernel,lib,mm,net,security,sound```
