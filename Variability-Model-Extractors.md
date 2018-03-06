<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

## 3.1 Variability Model Extractors
This kind of extractors is intended to extract information from variability models that are relevant for the later analysis. For instance, this may be:
* Extraction of defined variables (names), optionally with
  * Data types
  * Ranges
  * Number of outgoing / incoming / total constraint definitions
* Extraction of constraints in DIMACS format to facilitate SAT-solver based analysis.

The extractors are loaded with the mandatory parameter: ```variability.extractor.class = <class name>```.

Below, we list commonly used variability extractors and their capabilities as well how to configure them.

### 3.1.1 EmptyVariabilityModelExtractor
Does not axtract anything, required to disable variability model pipeline.

**Usage**

Requires the following configuration in the KernelHaven properties:

```variability.extractor.class = net.ssehub.kernel_haven.variability_model.EmptyVariabilityModelExtractor```

**Dependencies**
* None as it is provided by the infrastructure

### 3.1.2 KconfigReaderExtractor
A variability model extractor for **Kconfig**-based product lines based on the KconfigReader tool. This extractor is provided by the [KconfigReaderExtractor](http://jenkins.sse.uni-hildesheim.de/job/KernelHaven_KconfigReaderExtractor/lastSuccessfulBuild/artifact/build/jar/KconfigReaderExtractor_withsource.jar) extension.

**Capabilities**

This extractor reads the Kconfig model of the Linux Kernel. To do that, it has to modify the Linux source tree by calling ```make allyesconfig prepare``` on it. Be aware that this overrides any previously present ```.config``` file in the Linux source tree.

**Usage**

Requires the following configuration in the KernelHaven properties:

```variability.extractor.class = net.ssehub.kernel_haven.kconfigreader.KconfigReaderExtractor```

**Dependencies**
- Only runs on a Linux operating system.
- Requires a C compiler and ```make``` to be installed. On Ubuntu, just install the ```build-essential``` package via: ```sudo apt install build-essential```
- [KconfigReaderExtractor](http://jenkins.sse.uni-hildesheim.de/job/KernelHaven_KconfigReaderExtractor/lastSuccessfulBuild/artifact/build/jar/KconfigReaderExtractor_withsource.jar) installed in plug-ins folder

**Configuration**

In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:

- ```variability.extractor.find_locations```:  If set to true, the extractor will store source locations for each variable. Those locations represent occurrences of the variable in the files that KconfigReader used for generating the variability model. Default is false.

### 3.1.3 DIMACSVariabilityModelExtractor
A variability model extractor to parse a single [DIMACS](http://www.satcompetition.org/2009/format-benchmarks2009.html) file.

**Capabilities**

This extractors parsed the DIMACS file and creates variables based on a provided mapping in the comments.

**Usage**

Requires the following configuration in the KernelHaven properties:
```
variability.extractor.class = net.ssehub.kernel_haven.variability_model.DIMACSVariabilityModelExtractor
variability.input.file = <path to DIMACS file>
```
Expects comments in the following form (elements separated by white spaces, elements after the 4th index are ignored):

```c <number of the variable in DIMACS> <Name of the variable> <Optional type definition> ...```

**Dependencies**

None
