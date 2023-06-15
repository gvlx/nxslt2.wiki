# Passing Parameters to a Transformation

`nxslt2` allows to pass string parameters to a transformation. Parameters may be specified  using `name=value` or `name="value"` syntax. Parameter values that contain whitespace must be enclosed in quotes or apostrophes:

    nxslt2 source.xml style.xsl param1=value1 param2="value 2"

According to the **W3C XSLT 1.0 Recommendation**, parameter name is a [`QName`](https://web.archive.org/web/20080927173120/http://www.w3.org/TR/REC-xml-names/#NT-QName), which consists of an optional prefix and a local part delimited by a colon character. When prefix is specified, it must be bound to a namespace URI by a namespace declaration. Namespace declaration may be defined using `xmlns:prefix=namespaceURI` or `xmlns=namespaceURI` (for default namespace) syntax. Here are examples (note that both are equivalent):

    nxslt2 source.xml -pi foo:param="value" xmlns:foo="http://foo.com"
    nxslt2 source.xml -pi param="value" xmlns="http://foo.com"

Note: Parameter name cannot be "`xmlns`" or start with "`xmlns:`", because this identifies a namespace declaration. Namespace declarations and parameters may be entrered in any order, when the same namespace declaration or parameter occur more than once, the last definition takes precedence.