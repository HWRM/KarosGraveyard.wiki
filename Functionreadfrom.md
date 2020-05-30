Homeworld 2 : [Functionreadfrom](Functionreadfrom.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**readfrom(\[\<sFilename\>\])**  
  
**Description** *(from [LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png))*  

*"This function may be called in two ways. When called with a file name, it opens the named file, sets its handle as the value of **\_INPUT**, and returns this value. It does not close the current input file. When called without parameters, it closes the **\_INPUT** file, and restores **stdin** as the value of **\_INPUT**. If this function fails, it returns **nil**, plus a string describing the error.  
If filename starts with a **|**, then a piped input is opened, via function [popen](http://wiki.hw2.info/Functionpopen/edit "Create this page"). Not all systems implement pipes. Moreover, the number of files that can be open at the same time is usually limited and depends on the system."*

  
**Example**  

`  `

  
**Arguments**  

**\<sFilename\>**: the name of the file to read from. Closes the **\_INPUT** file, and restores **stdin** as the value of **\_INPUT** if omitted.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[popen](http://wiki.hw2.info/Functionpopen/edit "Create this page")

[LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionreadfrom?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionreadfrom/history "Click to view recent edits to this page") :: [2006-01-16 13:48:27](http://wiki.hw2.info/Functionreadfrom/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionreadfrom/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0831 seconds
