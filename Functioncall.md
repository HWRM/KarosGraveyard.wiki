Homeworld 2 : [Functioncall](Functioncall.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**call(\<fFunction\>, \<tArguments\> \[, \<sMode\> \[, \<fErrorHandler\>\]\])**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

"Calls function \<fFunction\> with the arguments given by the table \<tArguments\>. The call is equivalent to

  

`func(<tArguments>[1], <tArguments>[2], ..., <tArguments>[n])`

  

where **n** is the result of **getn(\<tArguments\>)** (see Section 6.1). All results from \<fFunction\> are simply returned by **call**.  
By default, if an error occurs during the call to \<fFunction\>, the error is propagated. If the string \<sMode\> contains "x", then the call is protected. In this mode, function call does not propagate an error, regardless of what happens during the call. Instead, it returns **nil** to signal the error (besides calling the appropriated error handler).  
If \<fErrorHandler\> is provided, the error function [\_ERRORMESSAGE](Function_ERRORMESSAGE.html) is temporarily set to \<fErrorHandler\>, while \<fFunction\> runs. In particular, if \<fErrorHandler\> is **nil**, no error messages will be issued during the execution of the called function."

  
  
**Example**  

`  `

  
**Arguments**  

**\<fFunction\>**: the function to call. Note: do not use trailing parentheses when entering the function name.  
**\<tArguments\>**: a table containing the arguments to pass to \<fFunction\>.  
**\<sMode\>**: if "x", then the function runs in protected mode. (optional)  
**\<fErrorHandler\>**: the function to call instead of [\_ERRORMESSAGE](Function_ERRORMESSAGE.html) in case of an error. (optional)

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[\_ERRORMESSAGE](Function_ERRORMESSAGE.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functioncall?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functioncall/history "Click to view recent edits to this page") :: [2006-01-16 12:56:55](http://wiki.hw2.info/Functioncall/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functioncall/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0803 seconds
