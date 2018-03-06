<!-- WIKIDOC CONFIG
--filename documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 12
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
.breakbefore { page-break-before: always; }
	h2 { margin-top: 3ex; font-size: 20px; }
.breakbefore { page-break-before: always; }
	h3 { margin-top: 3ex; 13.3px}
	p {text-align: justify }
    code {font-size: 12pt}
	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
tt,code {
 font-family:"SFMono-Regular",Consolas,"Liberation Mono",Menlo,Courier,monospace;
 font-size:12px
}
pre {
 margin-top:0;
 margin-bottom:0;
 font-family:"SFMono-Regular",Consolas,"Liberation Mono",Menlo,Courier,monospace;
 font-size:12px
}
.octicon {
 vertical-align:text-bottom
}
.Box {
 background-color:#fff;
 border:1px solid #d1d5da;
 border-radius:3px
}
.Box--condensed {
 line-height:1.25
}
.Box--condensed .Box-header {
 padding:8px 16px
}
.Box--condensed .Box-body {
 padding:8px 16px
}
.Box--condensed .Box-footer {
 padding:8px 16px
}
.Box--condensed .Box-btn-octicon.btn-octicon {
 padding:8px 16px;
 margin:-8px -16px;
 line-height:1.25
}
.Box--condensed .Box-row {
 padding:8px 16px
}
.Box--spacious .Box-header {
 padding:24px;
 line-height:1.25
}
.Box--spacious .Box-title {
 font-size:20px
}
.Box--spacious .Box-body {
 padding:24px
}
.Box--spacious .Box-footer {
 padding:24px
}
.Box--spacious .Box-btn-octicon.btn-octicon {
 padding:24px;
 margin:-24px -24px
}
.Box--spacious .Box-row {
 padding:24px
}
.Box-header {
 padding:16px;
 margin:-1px -1px 0 -1px;
 background-color:#f6f8fa;
 border-color:#d1d5da;
 border-style:solid;
 border-width:1px;
 border-top-left-radius:3px;
 border-top-right-radius:3px
}
.Box-title {
 font-size:14px;
 font-weight:600
}
.Box-body {
 padding:16px;
 border-bottom:1px solid #e1e4e8
}
.Box-body:last-of-type {
 margin-bottom:-1px;
 border-bottom-right-radius:2px;
 border-bottom-left-radius:2px
}
.Box-row {
 padding:16px;
 margin-top:-1px;
 list-style-type:none;
 border-top:1px solid #e1e4e8
}
.Box-row:first-of-type {
 border-top-color:transparent;
 border-top-left-radius:2px;
 border-top-right-radius:2px
}
.Box-row:last-of-type {
 border-bottom-right-radius:2px;
 border-bottom-left-radius:2px
}
.Box-row.Box-row--unread,.Box-row.unread {
 box-shadow:2px 0 0 #0366d6 inset
}
.Box-row.navigation-focus .Box-row--drag-button {
 color:#0366d6;
 cursor:-webkit-grab;
 cursor:grab;
 opacity:100
}
.Box-row.navigation-focus.is-dragging .Box-row--drag-button {
 cursor:-webkit-grabbing;
 cursor:grabbing
}
.Box-row.navigation-focus.sortable-chosen {
 background-color:#fafbfc
}
.Box-row.navigation-focus.sortable-ghost {
 background-color:#f6f8fa
}
.Box-row.navigation-focus.sortable-ghost .Box-row--drag-hide {
 opacity:0
}
.Box-row--focus-gray.navigation-focus {
 background-color:#f6f8fa
}
.Box-row--focus-blue.navigation-focus {
 background-color:#f1f8ff
}
.Box-row--hover-gray:hover {
 background-color:#f6f8fa
}
.Box-row--hover-blue:hover {
 background-color:#f1f8ff
}
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>KernelHaven</b> Documentation<br><span class='generated'>generated from github wiki: ###_WIKIDOC_GENDATE_###</span></div>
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
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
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


[![KernelHaven Demo](http://img.youtube.com/vi/IbNc-H1NoZU/0.jpg)](http://www.youtube.com/watch?v=IbNc-H1NoZU)

*http://www.youtube.com/watch?v=IbNc-H1NoZU*
