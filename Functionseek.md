Homeworld 2 : [Functionseek](Functionseek.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**seek(\<[FileHandle](http://wiki.hw2.info/FileHandle/edit "Create this page")\> \[, \<sWhence\>\] \[, \<iOffset\>\])**  
  
**Description** *(from [LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png))*  

"Sets and gets the file position, measured in bytes from the beginning of the file, to the position given by \<iOffset\> plus a base specified by the string \<sWhence\>, as follows:

  

"set"  
base is position 0 (beginning of the file);  
"cur"  
base is current position;  
"end"  
base is end of file;

  

In case of success, function **seek** returns the final file position, measured in bytes from the beginning of the file. If the call fails, it returns **nil**, plus a string describing the error.  
The default value for \<sWhence\> is "cur", and for \<iOffset\> is 0. Therefore, the call `seek(file)` returns the current file position, without changing it; the call `seek(file, "set")` sets the position to the beginning of the file (and returns 0); and the call `seek(file, "end")` sets the position to the end of the file, and returns its size."

  
**Example**  

`  `

  
**Arguments**  

**\<[FileHandle](http://wiki.hw2.info/FileHandle/edit "Create this page")\>**: the handle of the file. Note: I'm not sure what type of variable this is. -Mikail  
**\<sWhence\>**: Note: not really sure... -Mikail  
**\<iOffset\>**: Note: not really sure... -Mikail

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionseek?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionseek/history "Click to view recent edits to this page") :: [2006-01-16 13:53:30](http://wiki.hw2.info/Functionseek/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionseek/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0810 seconds
