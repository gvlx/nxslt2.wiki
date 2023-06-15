# Custom URI Resolving (`-r`)

`nxslt2` allows to specify a custom URI resolver ([XmlResolver](https://web.archive.org/web/20080927173136/http://msdn2.microsoft.com/en-us/library/system.xml.xmlresolver.aspx)) class to resolve URI references in `xsl:import/xsl:include` instructions (during XSLT stylesheet loading phase) and in `document()` function (during transformation phase). By default, `nxslt2` uses standard [XmlUrlResolver](https://web.archive.org/web/20080927173136/http://msdn2.microsoft.com/en-us/library/system.xml.xmlurlresolver.aspx) class to resolve resources referenced by "`file://`" and "`http://`" protocols, however, using `-r`, `-af` and `-an` options you can specify your custom XmlResolver to be used too. This allows to use such customized constructs as

    <xsl:include href="cache://style2.xsl"/>

or

    <xsl:apply-templates select="document('db://source2.xml')/*"/>

The semantics of the aforementioned options is as follows:

- `-r` option specifies partially or fully qualified URI resolver class name, e.g. Acme.Resolvers.CacheResolver. Partial name requires additional assembly specification using `-af` or `-an` options, but fully qualified class name (which always includes an assembly specifier) is all-sufficient. See MSDN for more info about [fully qualified class names](https://web.archive.org/web/20080927173136/http://msdn.microsoft.com/library/default.asp?url=/library/en-us/cpguide/html/cpconspecifyingfullyqualifiedtypenames.asp).
- `-af` option specifies a file name of the assembly, where the specified resolver class can be found.
- `-an` option specifies fully qualified name of the assembly in the [global assembly cache](https://web.archive.org/web/20080927173136/http://msdn.microsoft.com/library/default.asp?url=/library/en-us/cpguide/html/cpconglobalassemblycache.asp) (**GAC**), where the specified resolver class can be found.

Basically there are three ways to specify a custom URI resolver class:

1. By specifying both a resolver class name and an assembly filename. Consider a custom URI resolver `Acme.Resolvers.CacheResolver`, bundled into the `CacheResolver.dll` assembly. Then the command line might look like
```
    nxslt2 source.xml style.xsl -r Acme.Resolvers.CacheResolver \
        -af d:\acme\CacheResolver.dll
````
`nxslt2` then will load `d:\acme\CacheResolver.dll` assembly and instantiate `Acme.Resolvers.CacheResolver` class to use its instance as a resolver.

2. By specifying both a resolver class name and an assembly partial or full name. So when a custom URI resolver `Acme.Resolvers.CacheResolver` is installed into the `GAC` within `CacheResolver` assembly, the command line might look like
```
    nxslt2 source.xml style.xsl -r Acme.Resolvers.CacheResolver \
        -an "Acme.Resolvers.CacheResolver, Version=1.0.1173.28087, \
        culture=neutral, PublicKeyToken=49f505af2b7accbc"
```
`nxslt2` then will load `CacheResolver` assembly from the `GAC` and instantiate `Acme.Resolvers.CacheResolver` class to use its instance as a resolver.

3. By specifying fully quilified resolver class name. When a custom URI resolver `Acme.Resolvers.CacheResolver` is installed into the `GAC` within `CacheResolver` assembly, the command line might look like
```
    nxslt2 source.xml style.xsl \
    -r "Acme.Resolvers.CacheResolver,CacheResolver, Version=1.0.1173.28087, \
    culture=neutral, PublicKeyToken=49f505af2b7accbc"
```
`nxslt2` utility then will instantiate `Acme.Resolvers.CacheResolver` class by its fully qualified name to use its instance as a resolver. 

Note: `-r`, `-af` and `-an` options must be followed by their respective values, they can be specified in any order, `-af` and `-an` options are mutually exclusive.