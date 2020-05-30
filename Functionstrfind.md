Homeworld 2 : [Functionstrfind](Functionstrfind.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**strfind(\<sString\>, \<sPattern\> \[, \<iInit\> \[, \<bPlain\>\]\])**  
  
**Description** *(from [LUA 4 Manual: 6.2 String Manipulation](http://www.lua.org/manual/4.0/manual.html#6.2)![http://www.lua.org/manual/4.0/manual.html\#6.2](http://wiki.hw2.info/images/url.png))*  

*"Looks for the first match of \<sPattern\> in \<sString\>. If it finds one, then **strfind** returns the indices*\[sic: e.g., positions\] *of \<sString\> where this occurrence starts and ends; otherwise, it returns **nil**. If the pattern specifies captures (see [gsub](Functiongsub.html) below), the captured strings are returned as extra results. A third, optional numerical argument \<iInit\> specifies where to start the search; its default value is 1, and may be negative. A value of 1 as a fourth, optional argument \<bPlain\> turns off the pattern matching facilities, so the function does a plain 'find substring' operation, with no characters in pattern being considered 'magic'. Note that if plain is given, then \<iInit\> must be given too."*

  
**Example**  

`  `

  
**Arguments**  

**\<sString\>**: the string to search in.  
**\<sPattern\>**: the pattern to search for.  
**\<iInit\>**: the position to start searching at.  
**\<bPlain\>**: specifies that a 'plain' search should be done (i.e., one in which there are no 'magic' characters).

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[gsub](Functiongsub.html)

[LUA 4 Manual: 6.2 String Manipulation](http://www.lua.org/manual/4.0/manual.html#6.2)![http://www.lua.org/manual/4.0/manual.html\#6.2](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionstrfind?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionstrfind/history "Click to view recent edits to this page") :: [2006-01-16 14:00:49](http://wiki.hw2.info/Functionstrfind/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionstrfind/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0825 seconds
