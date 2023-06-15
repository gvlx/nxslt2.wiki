# Other Options
### Options file (`@file`)
The `@` option lets you specify a file that contains more options. The options in the specified file will be processed just as if they had been specified on the command line.

In an options file, multiple options can appear on one line. A single option specification must appear on one line (cannot span multiple lines). Options files can have comments that begin with the `#` symbol.

`nxslt2` processes the command options as they are encountered. Therefore, command line arguments can override previously listed options in options files. Conversely, options in an options file will override options listed previously on the command line or in other options files.

Here is a sample options file:

```
# specify custom resolver
-r Acme.MyResolver
-af d:\resolvers\acme.resolvers.dll

# XHTML output and turn off XInclude
-xhtml -xi
```
### Whitespace Stripping (`-xw`)
By default `nxslt2` preserves whitespace-only text nodes in a source XML tree as the W3C XSLT 1.0 Recommendation requires. Using `-xw` option you can enforce nxslt2 to strip those nodes from a source tree.

### Externals resolution (`-xe`)
By default `nxslt2` resolves external definitions such as `DTD `external subsets or external entity references when parsing source XML document and XSLT stylesheet document. Using `-xe` option you can disable this behaviour. (Note, that specifying `-xe` option may affect also validation process.

### Validation (`-v`)
By default `nxslt2 `doesn't validate source XML document and XSLT stylesheet. Using `-v` option you can turn validation of both documents on.

### Timings (`-t`)
`nxslt2 `allows to measure approximate transformation time using `-t` option. Measurands are as follows:

* Time to compile the stylesheet document
* Time to perform the transformation
* Total execution time

### Credentials (`-xmlc` and `-xslc`)
`nxslt2 `allows to specify user credentials to be used when loading XML source (`-xmlc` option) and XSLT stylesheet (`-xslc` option) documents. The credentials should be provided in the "`username:password@domain`" format (all parts are optional):

```
nxslt2 http://www.example.com/secure/source.xml \
    http://www.example.com/secure/style.xsl -xmlc name:psw -xslc name:psw
```

### Pretty printing (`-pp`)

`nxslt2` can be used to pretty print XML documents. When specifying `-pp` option (XSLT stylesheet must be omitted then), source XML is outputted in a nicely formatted indented way. `-pp` option can also be combined with others:
```
nxslt2 source.xml -pp
nxslt2 source.xml -pp -o pretty.xml
nxslt2 source.xml -xi -pp
```
### XML Inclusions (XInclude) (`-xi`)

`nxslt2` supports [XML Inclusions (XInclude) 1.0](https://web.archive.org/web/20080927173126/http://www.w3.org/TR/2002/CR-xinclude-20020917) via embedded [`XInclude.NET`](https://web.archive.org/web/20080927173126/http://mvp-xml.sf.net/xinclude) library. By default `XInclude` support is enabled for source XML. It can be disabled using `-xi` option.
### XHTML output mode (`-xhtml`)

`nxslt2` supports [XHTML output mode as defined by XSLT 2.0 spec](https://web.archive.org/web/20080927173126/http://www.w3.org/TR/xslt-xquery-serialization/#xhtml-output). It's off by default,  `-xhtml` option turns it on.
### XSLT 2.0-like Character Maps (`-cm`)

`nxslt2` supports XSLT 2.0-like character map declarations. For character mapping semantics see [http://www.w3.org/TR/xslt20/#character-maps](https://web.archive.org/web/20080927173126/http://www.w3.org/TR/xslt20/#character-maps). The only deviation from XSLT 2.0 is that "output", "character-map" and "output-character" elements must be in the "http://www.xmllab.net/nxslt" namespace:
```
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
  xmlns:nxslt="http://www.xmllab.net/nxslt">
    <nxslt:output use-character-maps="testmap"/>
    <nxslt:character-map name="testmap">
        <nxslt:output-character character="~" string="&nbsp;" />
    </nxslt:character-map>
```