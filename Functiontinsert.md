Homeworld 2 : [Functiontinsert](Functiontinsert.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**tinsert(\<tTable\> \[, \<iPos\>\] , \<vValue\>)**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

*"Inserts element \<vValue\> at table position \<iPos\>, shifting other elements to open space, if necessary. The default value for \<iPos\> is `n+1`, where **n** is the result of **getn(\<tTable\>)** (see Section 6.1), so that a call `tinsert(t,x)` inserts **x** at the end of table **t**. This function also sets or increments the field **n** of the table to `n+1`. This function is equivalent to the following Lua function, except that the table accesses are all raw (that is, without tag methods):"*

    function tinsert (t, ...)
        local pos, value
        local n = getn(t)
        if arg.n == 1 then
            pos, value = n+1, arg[1]
        else
            pos, value = arg[1], arg[2]
        end
        t.n = n+1;
        for i=n,pos,-1 do
            t[i+1] = t[i]
        end
        t[pos] = value
    end

  
  
**Example**  

`  `

  
**Arguments**  

**\<tTable\>**: the table to insert a new element into.  
**\<iPos\>**: the position within the table to insert the new element at. (optional)  
**\<vValue\>**: the value to set the new element to.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functiontinsert?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functiontinsert/history "Click to view recent edits to this page") :: [2006-01-16 14:05:01](http://wiki.hw2.info/Functiontinsert/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functiontinsert/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0810 seconds
