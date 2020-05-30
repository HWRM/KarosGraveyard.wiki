Homeworld 2 : [Functionsort](Functionsort.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**sort(\<tTable\> \[, \<Comp\>\])**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png))*  

*"Sorts table elements in a given order, in-place, from \<tTable\>\[1\] to \<tTable\>\[n\], where **n** is the result of **getn(\<tTable\>)** (see Section 6.1). If \<Comp\> is given, then it must be a function that receives two table elements, and returns* true *(that is, a value different from **nil**) when the first is less than the second (so that not comp(a\[i+1\], a\[i\]) will be true after the sort). If \<Comp\> is not given, then the standard Lua operator **\<** is used instead.  
The sort algorithm is not stable (that is, elements considered equal by the given order may have their relative positions changed by the sort)."*

  
**Example**  

`names = {"Peter", "Paul", "Mary"}`  
`grades = {Mary = 10, Paul = 7, Peter = 8}`  
`sort(names)` --\> Mary, Paul, Peter  
`sort(names, function (n1, n2) return grades[n1] > grades[n2] end)` --\> Mary, Peter, Paul

  
**Arguments**  

**\<tTable\>**: the table to sort.  
**\<Comp\>**: Not really sure what this is. -Mikail. Example taken from 'Programming in lua' to show how the 'comp' function works; it is useful to sort complex tables or a table in accordance to another table with common entries. -Sun Tzu

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[LUA 4 Manual: 6.1 Basic Functions](http://www.lua.org/manual/4.0/manual.html#6.1)![http://www.lua.org/manual/4.0/manual.html\#6.1](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionsort?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionsort/history "Click to view recent edits to this page") :: [2006-01-18 06:23:39](http://wiki.hw2.info/Functionsort/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionsort/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0851 seconds
