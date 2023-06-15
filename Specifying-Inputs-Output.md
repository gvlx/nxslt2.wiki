# Specifying Inputs

Location of a source XML document and a XSLT stylesheet may be specified either as a filename/URL or using a single dash `"-"` option, which means that the appropriate document should be read from the standard input stream. Here are examples:

```
nxslt2 source.xml style.xsl
nxslt2 C:\docs\links.xml C:\docs\style.xsl
nxslt2 http://www.foo.com/index.xml C:\docs\style.xsl
nxslt2 - style.xsl
nxslt2 C:\docs\links.xml -
```

Source XML document can be omitted using `-xs` option. This may be useful when running XSLT stylesheets that don't require source XML or load XML documents to process explicitly. In such cases instead of providing dummy XML document, just specify -xs option anywhere in the command line:

```
nxslt2 style.xsl -xs
```

XSLT stylesheet can be omitted too. Then nxslt2 performs an identity transformation by copying source XML to an output as is. The rest processing is done as usual. This can be useful to perform various manipulations with source XML, such as pretty printing, resolving XML Inclusions (XInclude), validation or stripping insignificant whitespace:

```
nxslt2 source.xml
nxslt2 source.xml -v -o valid.xml
nxslt2 source.xml -pp -o pretty.xml
nxslt2 source.xml -xw -o nowhitespace.xml
```

In addition, location of the XSLT stylesheet may be specified using `-pi` option, which means that the stylesheet document should be loaded from the URL, specified in the top-level "xml-stylesheet" processing instruction of the source XML document. This processing instruction must adhere to the format, defined in the W3C Recommendation "[Associating Style Sheets with XML documents](https://web.archive.org/web/20080927111644/http://www.w3.org/TR/xml-stylesheet)":

    <?xml-stylesheet type="text/xsl" href="style.xsl"?>

If `-pi` option is specified and the source XML document contains an "xml-stylesheet" processing instruction, its "href" pseudo-attribute value will be used as a stylesheet URL. Relative locations are resolved with respect to the base URI of the source XML document. For example, consider `links.xml` document in the `c:\docs directory`:

```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="style.xsl"?>
<links>
    <link url="http://www.google.com"/>
</links>
```

Then the following command

    nxslt2 c:\docs\links.xml -pi

will load `style.xsl` stylesheet from the `c:\docs` directory.

XSL stylesheet may also be embedded into the source XML document, see W3C XSLT 1.0 Recommendation, [2.7 Embedding Stylesheets](https://web.archive.org/web/20080927111644/http://www.w3.org/TR/xslt.html#section-Embedding-Stylesheets). nxslt2 supports such mechanism by allowing fragment identifier as a stylesheet URL in an "xml-stylesheet" processing instruction. Consider the following sample XML document with an embedded stylesheet:

```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="#style"?>
<links>
    <link url="http://www.google.com"/>
    <xsl:stylesheet version="1.0" 
        xmlns:xsl="http://www.w3.org/1999/XSL/Transform" id="style">
        <xsl:template match="/">
            ...
        </xsl:template>
    </xsl:stylesheet>
</links>
```

Then the same command

    nxslt2 c:\docs\links.xml -pi

will apply embedded stylesheet to the document.

Note: In order to be located, embedded `<xsl:stylesheet>` element must have either an attribute named "id", or any other attribute, defined in the DTD as being an ID typed.

# Specifying Output

`-o` option allows to redirect XSLT output to a named file. `-o` option must be followed by a filename:

    nxslt2 source.xml style.xsl -o result.html

If `-o` option is not specified, the output is sent to the standard output stream. Note, that stdout may be redirected using usual mechanisms and together with a single dash "`-`" option it allows to chain XSL transformations without creating any temporary files. For example, output from one transformation may be pipelined into a second transformation:

    nxslt2 links.xml style.xsl | nxslt2 - style2.xsl -o result.html

Error messages and timing information are always sent to the standard error stream.