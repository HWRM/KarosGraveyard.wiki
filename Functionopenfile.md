Homeworld 2 : [Functionopenfile](Functionopenfile.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**openfile(\<sFilename\>, \<sMode\>)**  
  
**Description** *(from [LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png))*  

"This function opens a file, in the mode specified in the string \<sMode\>. It returns a new file handle, or, in case of errors, **nil** plus a string describing the error. This function does not modify either **\_INPUT** or **\_OUTPUT**.

  

The mode string can be any of the following:  
"r"  
read mode;  
"w"  
write mode;  
"a"  
append mode;  
"r+"  
update mode, all previous data is preserved;  
"w+"  
update mode, all previous data is erased;  
"a+"  
append update mode, previous data is preserved, writing is only allowed at the end of file.

  

The mode string may also have a 'b' at the end, which is needed in some systems to open the file in binary mode. This string is exactlty what is used in the standard C function [fopen](http://www.elook.org/programming/c/fopen.html)![http://www.elook.org/programming/c/fopen.html](http://wiki.hw2.info/images/url.png)."

  
**Example**  

`  `

  
**Arguments**  

**\<sFilename\>**: the name of the file to open.  
**\<sMode\>**: the mode in which to open the file.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[fopen() - Stndard C I-O - C Programming Reference - eLook\_org](http://www.elook.org/programming/c/fopen.html)![http://www.elook.org/programming/c/fopen.html](http://wiki.hw2.info/images/url.png)

[LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionopenfile?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionopenfile/history "Click to view recent edits to this page") :: [2006-01-16 13:38:14](http://wiki.hw2.info/Functionopenfile/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionopenfile/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0803 seconds
