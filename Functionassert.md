Homeworld 2 : [Functionassert](Functionassert.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**assert(\<vVariable\> \[, \<sMessage\>\])**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

*"Issues an 'assertion failed\!' error when its argument \<vVariable\> is **nil**. This function is equivalent to the following Lua function:"*

    function assert (v, m)
        if not v then
            m = m or ""
            error("assertion failed!  " .. m)
        end
    end

  
**Example**  

`  `

  
**Arguments**  

**\<vVariable\>**: any declared variable.  
**\<sMessage\>**: optional message to print. The message 'assertion failed\!' is used by default.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionassert?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionassert/history "Click to view recent edits to this page") :: [2006-01-16 12:55:09](http://wiki.hw2.info/Functionassert/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionassert/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0739 seconds
