Homeworld 2 : [Functionread](Functionread.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**read(\[\<[FileHandle](http://wiki.hw2.info/FileHandle/edit "Create this page")\>,\] \<sFormat1\>, ...)**  
  
**Description** *(from [LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png))*  

"Reads file **\_INPUT**, or \<[FileHandle](http://wiki.hw2.info/FileHandle/edit "Create this page")\> if this argument is given, according to the given formats, which specify what to read. For each format, the function returns a string (or a number) with the characters read, or **nil** if it cannot read data with the specified format. When called without formats, it uses a default format that reads the next line (see below).  
The available formats are

  

"\*n"  
reads a number; this is the only format that returns a number instead of a string.  
"\*l"  
reads the next line (skipping the end of line), or nil on end of file. This is the default format.  
"\*a"  
reads the whole file, starting at the current position. On end of file, it returns the empty string.  
"\*w"  
reads the next word (maximal sequence of non--white-space characters), skipping spaces if necessary, or **nil** on end of file.  
number  
reads a string with up to that number of characters, or **nil** on end of file."

  
**Example**  

`  `

  
**Arguments**  

**\<[FileHandle](http://wiki.hw2.info/FileHandle/edit "Create this page")\>**: the handle of the file to read. Note: I'm not sure what type of variable this is. -Mikail  
**\<sFormat1\>** to **\<sFormatN\>**: strings specifying what to read.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.4 I/O Facilities](http://www.lua.org/manual/4.0/manual.html#6.4)![http://www.lua.org/manual/4.0/manual.html\#6.4](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionread?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionread/history "Click to view recent edits to this page") :: [2006-01-16 13:48:01](http://wiki.hw2.info/Functionread/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionread/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0822 seconds
