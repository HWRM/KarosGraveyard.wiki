Homeworld 2 : [Functionforeach](Functionforeach.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**foreach(\<tTable\>, \<fFunction\>)**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

*"Executes the given \<fFunction\> over all elements of \<tTable\>. For each element, the function is called with the index and respective value as arguments. If the function returns any non-**nil** value, then the loop is broken, and this value is returned as the final value of **foreach**. This function could be defined in Lua:"*

    function foreach (t, f)
        for i, v in t do
            local res = f(i, v)
            if res then return res end
        end
    end

  

*"The behavior of **foreach** is* undefined *if you change the table **t** during the traversal."*

  
**Example**  

`  `

  
**Arguments**  

**\<tTable\>**: the table to traverse.  
**\<fFunction\>**: the function to execute over all elements of \<tTable\>. Note: do not add trailing parentheses when entering the function name.

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionforeach?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionforeach/history "Click to view recent edits to this page") :: [2006-01-16 13:17:08](http://wiki.hw2.info/Functionforeach/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionforeach/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0775 seconds
