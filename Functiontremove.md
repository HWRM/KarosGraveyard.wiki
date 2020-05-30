Homeworld 2 : [Functiontremove](Functiontremove.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**tremove(\<tTable\> \[, \<iPos\>\])**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

*"Removes from table the element at position \<iPos\>, shifting other elements to close the space, if necessary. Returns the value of the removed element. The default value for \<iPos\> is **n**, where **n** is the result of **getn(table)** (see Section 6.1), so that a call `tremove(t)` removes the last element of table **t**. This function also sets or decrements the field **n** of the table to `n-1`.  
This function is equivalent to the following Lua function, except that the table accesses are all raw (that is, without tag methods):"*

    function tremove (t, pos)
        local n = getn(t)
        if n<=0 then return end
        pos = pos or n
        local value = t[pos]
        for i=pos,n-1 do
            t[i] = t[i+1]
        end
        t[n] = nil
        t.n = n-1
        return value
    end

  
**Example**  

`  `

  
**Arguments**  

**\<tTable\>**: the table to remove an element from.  
**\<iPos\>**: the position of the element within the table to remove.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functiontremove?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functiontremove/history "Click to view recent edits to this page") :: [2006-01-16 14:07:08](http://wiki.hw2.info/Functiontremove/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functiontremove/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0847 seconds
