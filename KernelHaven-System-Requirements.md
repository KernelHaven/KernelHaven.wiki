<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

It is hard to pin down exact numbers for the requirements of KernelHaven as those depend on the plugins and complexity of the analysis in question.

The most limiting factor is the amount of RAM.

The following examples should give you a rough idea of the restrictions:

***

**Extraction of CodeModel on the Kernel-Folder of the Linux Kernel (linux-4.14.14)**

*using UndertakerExtractor*

- successful:
  - Ubuntu 16.04 Virtual Machine, 1 CPU-Core, 4GB RAM
  - Docker-Container on macOS 10.13.2, 2 CPU-Cores, 4GB RAM
  - Docker-Container on macOS 10.13.2, 2 CPU-Cores, 8GB RAM
  - Ubuntu 16.04 Virtual Machine, 1 CPU-Core, 12GB RAM

***

**Dead Code Analysis on the Kernel-Folder of the Linux Kernel (linux-4.14.14)**

*using UndertakerExtractor, KbuildMinerExtractor, KconfigReaderExtractor*

- failed because of "Exception in thread "main" java.lang.OutOfMemoryError: Java heap space": 
  - Ubuntu 16.04 Virtual Machine, 1 CPU-Core, 4GB RAM
  - Docker-Container on macOS 10.13.2, 2 CPU-Cores, 4GB RAM

- successful:
  - Docker-Container on macOS 10.13.2, 2 CPU-Cores, 8GB RAM
  - Ubuntu 16.04 Virtual Machine, 1 CPU-Core, 12GB RAM