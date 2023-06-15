### Multiple Result Documents (`-mo`)

`nxslt2` allows to create multiple result documents using [exsl:document extension element](https://web.archive.org/web/20080927173131/http://www.exslt.org/exsl/elements/document/index.html), developed by the [EXSLT community initiative](https://web.archive.org/web/20080927173131/http://www.exslt.org/).

`XslCompiledTransform` class, which implements XSL Transformations in the .NET 2.0 Framework, doesn't support neither multiple outputs nor custom extension elements, so `nxslt2` implements support for multiple result documents by postprocessing XSL Transformation result tree using customized `XmlWriter` (see "[Producing Multiple Outputs from an XSL Transformation](https://web.archive.org/web/20080927173131/http://msdn.microsoft.com/library/en-us/dnexxml/html/xml06162003.asp)" article at MSDN for more details). Granting this `nxslt2` supports only a subset of the `exsl:document` element attributes:
```
<exsl:document
   href = { uri-reference }
   method = { "xml" | "text" }
   encoding = { string }
   omit-xml-declaration = { "yes" | "no" }
   standalone = { "yes" | "no" }
   doctype-public = { string }
   doctype-system = { string }
   indent = { "yes" | "no" }
   <-- Content: template -->
</exsl:document>
```
The following limitations apply when using `-mo` option: `<xsl:output>` element is ignored (instead you can control output of secondary output documents using  `<exsl:document>` element's attributes); principal output document is always outputted using XML output method (but secondary output documents can be XML or text); [`disable-output-escaping`](https://web.archive.org/web/20080927173131/http://www.w3.org/TR/xslt.html#disable-output-escaping) feature is ignored as always when transformation is done to an `XmlWriter`.

By default support for mutiple result documents turned off and can be turned on using `-mo` option:

    nxslt2 source.xml style.xsl -o result.html -mo

For more info about multiple result documents creation using `exsl:document` extension element see the [EXSLT formal description](https://web.archive.org/web/20080927173131/http://www.exslt.org/exsl/elements/document/index.html).

Note: It's good idea to put "`exsl`" namespace prefix into the "`exclude-result-prefixes`" attribute of the `xsl:stylesheet` element to avoid "`exsl`" namespace propagation into the transformation result documents.