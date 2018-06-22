<!-- WIKIDOC PDFONLY
<h2 style="page-break-before: always;">###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

The following sections introduce some commonly used extractor plug-ins for KernelHaven. They mostly focus on extracting data from the Linux Kernel and similar product lines. The extractors are related to one of the three extraction pipelines:
* [Variability Model Extractors](Variability-Model-Extractors)
* [Build Model Extractors](Build-Model-Extractors)
* [Code Extractors](Code-Model-Extractors)

The following table gives an brief overview of the provides extractors.
<table width="100%">
<tbody>
<tr>
<th>Extractor</th>
<th>Artifacts</th>
<th>Description</th>
<th>OS</th>
<th>License</th>
</tr>
<tr>
<th colspan="5">Variability Model Extractors</th>
</tr>
<tr>
<th>DIMACS&shy;Variability&shy;Model&shy;Extractor</th>
<td>Single DIMACS file</td>
<td>Converts a single DIMACS file.</td>
<td>Any OS</td>
<td><a href="https://www.apache.org/licenses/LICENSE-2.0.html">Apache License 2.0</a></td>
</tr>
<tr>
<th><a href="https://github.com/KernelHaven/KconfigReaderExtractor">Kconfig&shy;Reader&shy;Extractor</a></th>
<td>Kconfig files</td>
<td>Converts Kconfig models, requires the base folder.</td>
<td>Linux</td>
<td><a href="https://www.gnu.org/licenses/gpl-3.0.html">GPLv3</a></td>
</tr>
  <tr>
<th colspan="5">Build Model Extractors</th>
</tr>
<tr>
<th><a href="https://github.com/KernelHaven/KbuildMinerExtractor">Kbuild&shy;Miner&shy;Extractor</a></th>
<td>KBuild / Makefile</td>
<td>Parses heuristically KBuild files.</td>
<td>Any</td>
<td><a href="https://www.gnu.org/licenses/gpl-3.0.html">GPLv3</a></td>
</tr>
  <tr>
<th colspan="5">Code Model Extractors</th>
</tr>
<tr>
<th><a href="https://github.com/KernelHaven/UndertakerExtractor">Undertaker&shy;Extractor</a></th>
<td>*.c, *.h, *.s</td>
<td>Extracts preprocessoer blocks from code files.</td>
<td>Linux</td>
<td><a href="https://www.gnu.org/licenses/gpl-3.0.html">GPLv3</a></td>
</tr>
<tr>
<th><a href="https://github.com/KernelHaven/CodeBlockExtractor">CodeBlockExtractor</a></th>
<td>*.c, *.h, *.s</td>
<td>Extracts preprocessoer blocks from code files.</td>
<td>Any OS</td>
<td><a href="https://www.apache.org/licenses/LICENSE-2.0.html">Apache License 2.0</a></td>
</tr>
<tr>
<th><a href="https://github.com/KernelHaven/srcMLExtractor">srcML&shy;Extractor</a></th>
<td>*.c, *.h</td>
<td>Extracts a coarse-grained AST containing variability information.</td>
<td>Any OS</td>
<td><a href="https://www.gnu.org/licenses/gpl-3.0.html">GPLv3</a></td>
</tr>
</tr>
<tr>
<th><a href="https://github.com/KernelHaven/TypeChefExtractor">TypeChef&shy;Extractor</a></th>
<td>*.c</td>
<td>Extracts a 150% variability-aware and macro-aware AST containing all legal code combinations. Requires much memory and is very slow (compared with the other extractors). Further, it requires a detailed configuration of headers and non-Boolean Features. Provides the most detailed information.</td>
<td>Any OS</td>
<td><a href="https://www.apache.org/licenses/LICENSE-2.0.html">Apache License 2.0</a></td>
</tr>
</tbody>
</table>