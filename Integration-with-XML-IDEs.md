Along with using in command line, `nxslt2` utility can be integrated into various XML and XSLT IDEs as an external XSLT processor.

To use `nxslt2` with [XML Spy](https://web.archive.org/web/20080927173146/http://www.xmlspy.com/): open _Tools/Options_ menu item, in _Options_ window click on _XSL_ tab, turn "_External XSL transformation program_" radiobox on and enter the following command into the input field: "`{path-to-nxslt2}\nxslt2.exe %1 %3 -o %2`".

Intergration with [Xselerator](https://web.archive.org/web/20080927173146/http://www.topxml.com/xselerator/default.asp): open _Options/Environment Options_, click on _Transformation _tab, click on _Add_ button to add `nxslt2` as another transformation engine, fill into the _fields_: `Menu` _name_: `nxslt2`, _Executable_: (browse to `nxslt2.exe`), _Parameters_: `%xml% %xsl% -o %out%` Click _Ok_, turn _nxslt_ radiobutton on, click _OK_, done.

Integration with [XMLwriter](https://web.archive.org/web/20080927173146/http://xmlwriter.net/): [see here](https://web.archive.org/web/20080927173146/http://xmlwriter.net/user_tools/nxslt.shtml).