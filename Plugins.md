<!-- WIKIDOC PDFONLY
<h2 style="page-break-before: always;">###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

The following list provides an overview about required and optional plug-in combinations (plug-in in row uses plug-in in column). For instance, FeatureEffectAnalysis requires CnfUtils. Note: The ConfigurationMismatchAnalysis may operate on already extracted data. In this case only the CnfUtils are required. Otherwise the FeatureEffectAnalysis and all its required plug-ins are required:

<table width="100%">
  <tr>
    <!-- Header -->
    <td align="center"></td>
    <th><a href="https://github.com/KernelHaven/CnfUtils">CnfUtils</a></th>
    <th><a href="https://github.com/KernelHaven/IOUtils">IOUtils</a></th>
    <th><a href="https://github.com/KernelHaven/NonBooleanUtils">NonBooleanUtils</a></th>
    <th><a href="https://github.com/KernelHaven/KconfigReaderExtractor">KconfigReader</a></th>
    <th><a href="https://github.com/KernelHaven/UndertakerExtractor">Undertaker</a></th>
    <th><a href="https://github.com/KernelHaven/CodeBlockExtractor">CodeBlock</a></th>
    <th><a href="https://github.com/KernelHaven/TypeChefExtractor">TypeChef</a></th>
    <th><a href="https://github.com/KernelHaven/srcMLExtractor">srcML</a></th>
    <th><a href="https://github.com/KernelHaven/KbuildMinerExtractor">KbuildMiner</a></th>
    <th><a href="https://github.com/KernelHaven/UnDeadAnalyzer">UnDead</a></th>
    <th><a href="https://github.com/KernelHaven/FeatureEffectAnalysis">FeatureEffect</a></th>
    <th><a href="https://github.com/KernelHaven/MetricHaven">MetricHaven</a></th>
    <th><a href="https://github.com/KernelHaven/ConfigurationMismatchAnalysis">Configuration Mismatches</a></th>
  </tr>
  <tr>
    <th align="center" colspan="14">Utilities</th>
  </tr>
  <tr>
    <!-- CnfUtils -->
    <th><a href="https://github.com/KernelHaven/CnfUtils">CnfUtils</a></th>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- IOUtils -->
    <th><a href="https://github.com/KernelHaven/IOUtils">IOUtils</a></th>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- NonBooleanUtils -->
    <th><a href="https://github.com/KernelHaven/NonBooleanUtils">NonBooleanUtils</a></th>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <th align="center" colspan="14">Extractors</th>
  </tr>
  <tr>
    <!-- KconfigReaderExtractor -->
    <th><a href="https://github.com/KernelHaven/KconfigReaderExtractor">KconfigReader</a></th>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- UndertakerExtractor -->
    <th><a href="https://github.com/KernelHaven/UndertakerExtractor">Undertaker</a></th>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- CodeBlockExtractor -->
    <th><a href="https://github.com/KernelHaven/CodeBlockExtractor">CodeBlock</a></th>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- TypeChefExtractor -->
    <th><a href="https://github.com/KernelHaven/TypeChefExtractor">TypeChef</a></th>
    <td align="center">&#9899;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- srcMLExtractor -->
    <th><a href="https://github.com/KernelHaven/srcMLExtractor">srcML</a></th>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- KbuildMinerExtractor -->
    <th><a href="https://github.com/KernelHaven/KbuildMinerExtractor">KbuildMiner</a></th>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <th align="center" colspan="14">Analyses</th>
  </tr>
  <tr>
    <!-- UnDeadAnalyzer -->
    <th><a href="https://github.com/KernelHaven/UnDead">UnDeadAnalyzer</a></th>
    <td align="center"></td>
    <td align="center">&#9786;</td>
    <td align="center"></td>
    <td align="center">&#9899;</td>
    <td align="center">&#9899;<sup>1</sup></td>
    <td align="center">&#9899;<sup>1, &#9786;</sup></td>
    <td align="center">&#9899;<sup>1</sup></td>
    <td align="center">&#9899;<sup>1</sup></td>
    <td align="center">&#9786;</td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- FeatureEffectAnalyzer -->
    <th><a href="https://github.com/KernelHaven/FeatureEffect">FeatureEffectAnalyzer</a></th>
    <td align="center">&#9899;</td>
    <td align="center">&#9786;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">&#9899;<sup>1</sup></td>
    <td align="center">&#9899;<sup>1, &#9786;</sup></td>
    <td align="center">&#9899;<sup>1</sup></td>
    <td align="center">&#9899;<sup>1</sup></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- MetricHaven -->
    <th><a href="https://github.com/KernelHaven/MetricHaven">MetricHaven</a></th>
    <td align="center"></td>
    <td align="center">&#9786;</td>
    <td align="center"></td>
    <td align="center">&#9786;</td>
    <td align="center">&#9889;</td>
    <td align="center">&#9889;</td>
    <td align="center">&#9898;<sup>1</sup></td>
    <td align="center">&#9899;<sup>1, &#9786;</sup></td>
    <td align="center">&#9786;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">X</td>
    <td align="center"></td>
  </tr>
  <tr>
    <!-- Configuration Mismatches -->
    <th><a href="https://github.com/KernelHaven/ConfigurationMismatchAnalysis">Configuration Mismatches</a></th>
    <td align="center">&#9899;</td>
    <td align="center">&#9899;</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">&#9786;</td>
    <td align="center"></td>
    <td align="center">X</td>
  </tr>
</table> 

Legend:
<pre>
&#9899;: Required (provides required information/functionality)
&#9898;: May be used in future (provides required information/functionality), currently not implemented
&#9889;: Won't work (does not provide required information/functionality)
&#9786;: May be used to improve results (provides optional information/functionality)
<sup>1</sup>: One of those plug-ins is required
<sup>&#9786;</sup>: Suggested plug-in if multiple can be used (based on development status / testing / experience)
X: Self reference
</pre>