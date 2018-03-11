<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

For the most part, you can treat the KernelHaven-Wiki as you would do with any other github-wiki with the only exception being the handling of headings.

Github uses the filename of the md-file for the main heading of each section in the wiki.
To ensure the same thing happens in the gererated pdf, include the following at the 
beginning of each md-file (adjust ```<h*> ... </h*>``` accordingly when writing a main section (h1), subsection (h2) or subsubsection (h3)):

```
<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->
```

If you want to deviate from using filenames as the title for the pdf, you can replace
```###_WIKIDOC_TITLE_###``` with the desired heading-text.

Furthermore subsequent headings within a single markdown file defined by the markdown syntax must also be consistent with the h* definition as described above:

```
# main section
## subsection
### subsubsection
```

Do not forget to add a markdown-file to the ```_Sidebar.md``` as soon as you want to include it in the documentation. This file serves as a Table of Contents when viewing the wiki online and is used for ordering the markdown-files when creating a pdf from the wiki.

### How to generate a pdf from the KernelHaven-Wiki

```
Prerequisites for Linux  : python2, pandoc, zlib, fontconfig, freetype, libX11, libXext, libXrender
Prerequisites for macOs  : python2, pandoc
                           you can use homebrew https://brew.sh as a  package manager to 
                           install the required packages easily on macOs.
                           python2 is already included by default current macOs-versions.
Prerequisites for Windows: python2, pandoc
                           you can use chocolatey https://chocolatey.org/install as a 
                           package manager to install the required packages easily on 
                           windows
```

pandoc must be at least version 2.0 to support the `gfm` reader. For previous versions, replace
`-r gfm` with `-r markdown_github` in the pandoc call in `wikidoc.py` and `enhancedWikidoc.py`
(the `markdown_github` reader is less accurate than the new `gfm` reader).

1. Clone the wiki-repo (https://github.com/KernelHaven/KernelHaven.wiki.git) locally on your machine.

2.  Open a command line prompt and change the working directory to the root folder of the repository with ```cd```

3a. for Linux issue the following command:
    ```python wikidoc.py ./wkhtmltox-linux/bin/wkhtmltopdf ./```

3b. for macOs issue the following command:
    ```python wikidoc.py ./wkhtmltox-macos/bin/wkhtmltopdf ./```

3c. for windows issue the following command:
    ```python wikidoc.py ./wkhtmltox-windows/bin/wkhtmltopdf.exe ./```
