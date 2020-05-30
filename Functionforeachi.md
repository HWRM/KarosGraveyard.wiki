Homeworld 2 : [Functionforeachi](Functionforeachi.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**foreachi(\<tTable\>, \<fFunction\>)**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

*"Executes the given \<fFunction\> over the numerical indices of \<tTable\>. For each index, the function is called with the index and respective value as arguments. Indices are visited in sequential order, from **1** to **n**, where **n** is the result of **getn(\<tTable\>)** (see Section 6.1). If the function returns any non-**nil** value, then the loop is broken, and this value is returned as the final value of **foreachi**. This function could be defined in Lua:"*

    function foreachi (t, f)
        for i=1, getn(t) do
            local res = f(i, t[i])
            if res then return res end
        end
    end

  
**Example**  

`  `

  
**Arguments**  

**\<tTable\>**: the table to traverse.  
**\<fFunction\>**: the function to execute over all elements of \<tTable\>. Note: do not add trailing parentheses when entering the function name.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionforeachi?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionforeachi/history "Click to view recent edits to this page") :: [2006-01-16 13:18:18](http://wiki.hw2.info/Functionforeachi/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionforeachi/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0547 seconds
