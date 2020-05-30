Homeworld 2 : [Functiongetn](Functiongetn.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**getn(\<tTable\>)**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

*"Returns the 'size' of a table, when seen as a list. If the table has an **n** field with a numeric value, this value is the 'size' of the table. Otherwise, the 'size' is the largest numerical index with a non-**nil** value in the table. This function could be defined in Lua:"*

    function getn (t)
        if type(t.n) == "number" then return t.n end
        local max = 0
        for i, _ in t do
            if type(i) == "number" and i>max then max=i end
        end
        return max
    end

  
**Example**  

`  `

  
**Arguments**  

**\<tTable\>**: the table to get the size of.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functiongetn?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functiongetn/history "Click to view recent edits to this page") :: [2006-01-16 13:22:04](http://wiki.hw2.info/Functiongetn/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functiongetn/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0767 seconds
