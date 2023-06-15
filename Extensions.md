# Custom extension functions (`-ext`)

`nxslt2` allows to specify [XSLT extension object](https://web.archive.org/web/20080927173141/http://msdn2.microsoft.com/library/tf741884(en-us,vs.80).aspx) classes, whose public methods then can be used as extension functions in an XSLT stylesheet. `-ext` option must be followed by a comma-separated list of namespace-qualified extension object class names. Each class name must be bound to a namespace URI using prefixes as when providing XSLT parameters. `-an` and `-af` options can be used to specify an assembly to load classes from in the same manner it's described in the "Custom URI Resolving" section. Here are some samples of using custom extension functions
```
nxslt2 source.xml style.xsl -ext Acme.Extensions xmlns="http://acme.com"
nxslt2 source.xml style.xsl -ext a:Acme.Extensions xmlns:a="http://acme.com"
nxslt2 source.xml style.xsl -ext a:Acme.Extensions,b:Acme.Ext2 \             
    xmlns:a="http://acme.com" xmlns:b="http://acme2.com"
nxslt2 source.xml style.xsl -ext a:Acme.Extensions xmlns:a="http://acme.com" \
    -af d:\acme\Extensions.dll
```
### EXSLT extenstion functions
`nxslt2` supports rich library (70+ functions) of the [EXSLT](https://web.archive.org/web/20080927173141/http://www.exslt.org/) and [EXSLT.NET](https://web.archive.org/web/20080927173141/http://mvp-xml.sf.net/exslt) extension functions via embedded [EXSLT.NET](https://web.archive.org/web/20080927173141/http://mvp-xml.sf.net/exslt) library. EXSLT support is enabled by default and cannot be disabled in this version. Find full list of supported EXSLT extension functions plus additional [EXSLT.NET](https://web.archive.org/web/20080927173141/http://mvp-xml.sf.net/exslt) proprietary extension functions in the [EXSLT.NET documentation](https://web.archive.org/web/20080927173141/http://mvp-xml.sf.net/exslt/#funclist).