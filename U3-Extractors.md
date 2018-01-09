<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

The following sections introduce some commonly used extractor plug-ins for KernelHaven. They mostly focus on extracting data from the Linux Kernel and similar product lines.

### U3.1 KconfigReaderExtractor
A variability model extractor for Kconfig product lines based on the KconfigReader tool.

#### U3.1.1 Capabilities
This extractor reads the Kconfig model of the Linux Kernel. To do that, it has to modify the Linux source tree by calling ```make allyesconfig prepare``` on it. Be aware that this overrides any previously present ```.config``` file in the Linux source tree.

#### U3.1.2 Usage
Set ```variability.extractor.class``` to ```net.ssehub.kernel_haven.kconfigreader.KconfigReaderExtractor``` in the KernelHaven properties.

#### U3.1.3 Dependencies
Set variability.extractor.class to net.ssehub.kernel_haven.kconfigreader.KconfigReaderExtractor in the KernelHaven properties.

- Only runs on a Linux operating system.
- Requires a C compiler and ```make``` to be installed. On Ubuntu, just install the ```build-essential``` package via: ```sudo apt install build-essential```

#### U3.1.4 Configuration
In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:

- ```variability.extractor.find_locations```:  If set to true, the extractor will store source locations for each variable. Those locations represent occurrences of the variable in the files that KconfigReader used for generating the variability model. Default is false.

### U3.2 KbuildMinerExtractor

A build model extractor for Kconfig product lines based on the KbuildMiner tool.
#### U3.2.1 Capabilities
This extractor finds conditional compilation settings in the Kbuild files (```Kbuild*```, ```Makefile*```) of the Linux Kernel.

#### U3.2.2 Usage
Set ```build.extractor.class``` to ```net.ssehub.kernel_haven.kbuildminer.KbuildMinerExtractor``` in the KernelHaven properties.

#### U3.2.3 Dependencies
None.

#### U3.2.4 Configuration
In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```build.extracator.top_folders```: Comma-separated list of top-folders to analyze in the product line. By default, this is generated for the Linux Kernel from the ```arch``` setting as follows: ```arch/<arch>,block,crypto,drivers,firmware,fs,init,ipc,kernel,lib,mm,net,security,sound```

### U3.3 UndertakerExtractor
A code model extractor for #ifdefs based on the Undertaker tool.

#### U3.3.1 Capabilities
This extractor finds ```#ifdef``` (and similar) blocks in source files (*.c, *.h, *.S) and extracts the hierarchical condition structure.

#### U3.3.2 Usage
Set ```code.extractor.class``` to ```net.ssehub.kernel_haven.undertaker.UndertakerExtractor``` in the KernelHaven properties.

#### U3.3.3 Dependencies
- Only runs on a Linux operating system.

#### U3.3.4 Configuration
In addition to the default ones, this extractor has the following configuration options in the KernelHaven properties:
- ```code.extractor.hang_timeout```: Undertaker has a bug where it hangs forever on some few files of the Linux Kernel. This setting defines a timeout in milliseconds until the undertaker executable is forcibly terminated. The default value is 20000.

### U3.4 TypeChefExtractor
A code model extractor for C code based on the TypeChef tool.

#### U3.4.1 Capabilities
This extractor extracts a variability-aware abstract syntax tree (AST) from C code files (*.c) and considers preprocessor macros.

#### U3.4.2 Usage
Set ```code.extractor.class``` to ```net.ssehub.kernel_haven.typechef.TypechefExtractor``` in the KernelHaven properties.

#### U3.4.3 Dependencies
- The CnfUtils plugin.

#### U3.4.4 Configuration
TODO
