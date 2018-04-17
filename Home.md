<!-- WIKIDOC CONFIG
--filename Manual.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--header-font-name LiberationSans
--header-font-size 8
--header-spacing 10
--header-left "University of Hildesheim, SSE"
--header-right "[doctitle]"
--header-line
--footer-font-name LiberationSans
--footer-font-size 8
--footer-spacing 10
--footer-right "[page] of [topage]"
--footer-line
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<!DOCTYPE html>
<html>
	<head>
		<title>KernelHaven Documentation</title>
		<meta charset="UTF-8">
		<meta name="viewport" content="width=device-width, initial-scale=1.0">
		<style type='text/css'>
			/* Liberation Sans */
			@font-face {
				font-family: liberationSans;
				src: url(fonts/LiberationSans-Regular.ttf);
			}
			@font-face {
				font-family: liberationSans;
				src: url(fonts/LiberationSans-Italic.ttf);
				font-style: italic;
			}
			@font-face {
				font-family: liberationSans;
				src: url(fonts/LiberationSans-Bold.ttf);
				font-weight: bold;
			}
			@font-face {
				font-family: liberationSans;
				src: url(fonts/LiberationSans-BoldItalic.ttf);
				font-style: italic;
				font-weight: bold;
			}

			/* Liberation Mono */
			@font-face {
				font-family: liberationMono;
				src: url(fonts/LiberationMono-Regular.ttf);
			}
			@font-face {
				font-family: liberationMono;
				src: url(fonts/LiberationMono-Italic.ttf);
				font-style: italic;
			}
			@font-face {
				font-family: liberationMono;
				src: url(fonts/LiberationMono-Bold.ttf);
				font-weight: bold;
			}
			@font-face {
				font-family: liberationMono;
				src: url(fonts/LiberationMono-BoldItalic.ttf);
				font-style: italic;
				font-weight: bold;
			}

html {
    font-family: liberationSans, sans-serif;
    font-size: 16pt;
    text-align: justify;
}
			.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
			.generated { font-size: 14px; }

			table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
			tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
			table tr:first-child { background-color: #ddd; }
			table td { font-family: liberationSans, sans-serif; font-size: 12pt; vertical-align: top;
padding: 5px; }
th, td  {
    border: 1px solid black;
}
tr:nth-child(even) {
    background-color: #f6f8fa;
}

			h1 { page-break-before: always; font-size: 26pt; }
			h2 { margin-top: 3ex; font-size: 22pt; }
			h3 { margin-top: 3ex; font-size: 18pt; }

			/* p { text-align: justify } */
			code {
				background-color: lightgrey;
				font-size: 13pt;
				font-family: liberationMono, monospace !important;
				position: relative;
				display: inline-block;
				padding: 1px;
				height: auto;
			}

			.breakbefore { page-break-before: always; }

			.wiki_only { display: none; }

			pre {
				background-color: lightgrey;
				padding: 5px;
				height: auto;
				width: 95%;
			}

			@media print {
				body {
					overflow:hidden;
				}
			}

			a.sourceLine { display: inline-block; line-height: 1.25; text-align: left;}
			a.sourceLine { pointer-events: none; color: inherit; text-decoration: inherit; }
			a.sourceLine:empty { height: 1.2em; position: absolute; }


			code.sourceCode { white-space: pre; position: relative; }
			div.sourceCode { margin: 1em 0; }
			pre.sourceCode { margin: 0; white-space: pre; }
			@media screen {
				.sourceCode { overflow: visible; }
				a.sourceLine::before { text-decoration: underline; }
			}
			@media print {
				code.sourceCode { white-space: pre-wrap; }
				a.sourceLine { text-indent: -1em; padding-left: 1em; }
			}
			pre.numberSource a.sourceLine
			{ position: relative; }
			pre.numberSource a.sourceLine:empty
			{ position: absolute; }
			pre.numberSource a.sourceLine::before
			{ content: attr(data-line-number);
				position: absolute; left: -5em; text-align: right; vertical-align: baseline;
				border: none; pointer-events: all;
				-webkit-touch-callout: none; -webkit-user-select: none;
				-khtml-user-select: none; -moz-user-select: none;
				-ms-user-select: none; user-select: none;
				padding: 0 4px; width: 4em;
				color: #aaaaaa;
			}
			pre.numberSource { margin-left: 3em; border-left: 1px solid #aaaaaa;  padding-left: 4px; }
			div.sourceCode {
				background-color: lightgrey;
				padding: 5px;
				height: auto;
				width:95%;
			}
			code span.al { color: #ef2929; } /* Alert */
			code span.an { color: #8f5902; font-weight: bold; font-style: italic; } /* Annotation */
			code span.at { color: #646464; } /* Attribute / Annotation */
			code span.bn { color: #0000cf; } /* BaseN */
			code span.cf { color: #204a87; font-weight: bold; } /* ControlFlow */
			code span.ch { color: #4e9a06; } /* Char */
			code span.cn { color: #000000; } /* Constant */
			code span.co { color: #3f7f5f; font-style: italic; } /* Comment */
			code span.cv { color: #8f5902; font-weight: bold; font-style: italic; } /* CommentVar */
			code span.do { color: #8f5902; font-weight: bold; font-style: italic; } /* Documentation */
			code span.dt { color: #7f0055; } /* DataType */
			code span.dv { color: #0000cf; } /* DecVal */
			code span.er { color: #a40000; font-weight: bold; } /* Error */
			code span.ex { } /* Extension */
			code span.fl { color: #0000cf; } /* Float */
			code span.fu { color: #000000; } /* Function */
			code span.im { } /* Import */
			code span.in { color: #8f5902; font-weight: bold; font-style: italic; } /* Information */
			code span.kw { color: #7f0055; } /* Keyword */
			code span.op { color: #000000; font-weight: bold; } /* Operator */
			code span.ot { color: #000000; } /* Other */
			code span.pp { color: #8f5902; font-style: italic; } /* Preprocessor */
			code span.sc { color: #000000; } /* SpecialChar */
			code span.ss { color: #2a00ff; } /* SpecialString */
			code span.st { color: #2a00ff; white-space: pre; } /* String */
			code span.va { color: #000000; } /* Variable */
			code span.vs { color: #4e9a06; } /* VerbatimString */
			code span.wa { color: #8f5902; font-weight: bold; font-style: italic; } /* Warning */


body {counter-reset: h2}
h2 {counter-reset: h3}
h3 {counter-reset: h4}
h4 {counter-reset: h5}
h5 {counter-reset: h6}

h2:before {counter-increment: h2; content: counter(h2) ". "}
h3:before {counter-increment: h3; content: counter(h2) "." counter(h3) ". "}
h4:before {counter-increment: h4; content: counter(h2) "." counter(h3) "." counter(h4) ". "}
h5:before {counter-increment: h5; content: counter(h2) "." counter(h3) "." counter(h4) "." counter(h5) ". "}
h6:before {counter-increment: h6; content: counter(h2) "." counter(h3) "." counter(h4) "." counter(h5) "." counter(h6) ". "}

h2.nocount:before, h3.nocount:before, h4.nocount:before, h5.nocount:before, h6.nocount:before { content: ""; counter-increment: none } 

		</style>
	</head>
	<body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
	</body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
		<div class='covertitle'>
			<b>KernelHaven</b> Documentation<br />
			<span class='generated'>Generated from GitHub Wiki on ###_WIKIDOC_GENDATE_###</span>
		</div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
			xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
			xmlns:outline="http://wkhtmltopdf.org/outline"
			xmlns="http://www.w3.org/1999/xhtml">
	<xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
				doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
				indent="yes" />
	<xsl:template match="outline:outline">
		<html>
			<head>
				<title>Contents</title>
				<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
				<style>
					h1 {
						text-align: left;
						font-size: 20pt;
						font-family: LiberationSans, sans-serif;
					}
					div {border-bottom: 1px dotted rgb(200,200,200);}
					span {float: right;}
					li {list-style: none;}
					ul {
						font-size: 12pt;
						font-family: LiberationSans, sans-serif;
					}
					ul ul {font-size: 100%; }
					ul {padding-left: 0em; }
					ul ul {padding-left: 1em;}
					a {text-decoration:none; color: black;}
					ul.toplevel li { margin-bottom: 1em;  }
					ul.sublevels li { margin-bottom: 0em;  }
					ul li:last-child { margin-bottom: 1em; }
				</style>
			</head>
			<body>
				<h1>Contents</h1>
				<ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
			</body>
		</html>
	</xsl:template>
	<xsl:template match="outline:item">
		<li>
			<xsl:if test="(@title!='') and (@title!='Contents')">
				<div>
					<a>
						<xsl:if test="@link">
							<xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
						</xsl:if>
						<xsl:if test="@backLink">
							<xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
						</xsl:if>
						<xsl:value-of select="@title" />
					</a>
					<span> <xsl:value-of select="@page" /> </span>
				</div>
			</xsl:if>
			<ul class="sublevels">
				<xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
				<xsl:apply-templates select="outline:item"/>
			</ul>
		</li>
	</xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of wikidoc config section -->

<!-- WIKIDOC PDFONLY
<h1>Introduction</h1>
WIKIDOC PDFONLY -->

This documentation provides information on the KernelHaven infrastructure.

KernelHaven offers a generic infrastructure for performing different analyses on product lines. Alongside the main infrastrucure, a selection of plugins exists for this infrastructure.


[![KernelHaven Demo](https://img.youtube.com/vi/IbNc-H1NoZU/0.jpg)](https://www.youtube.com/watch?v=IbNc-H1NoZU)

*https://www.youtube.com/watch?v=IbNc-H1NoZU*
