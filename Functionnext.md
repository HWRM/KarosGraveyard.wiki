Homeworld 2 : [Functionnext](Functionnext.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**next(\<tTable\>, \[\<Index\>\])**  
  
**Description**  

"Allows a program to traverse all fields of a table. Its first argument is a table and its second argument is an index in this table. **next** returns the next index of the table and the value associated with the index. When called with **nil** as its second argument, next returns the first index of the table and its associated value. When called with the last index, or with **nil** in an empty table, next returns **nil**. If the second argument is absent, then it is interpreted as **nil**.  
Lua has no declaration of fields; semantically, there is no difference between a field not present in a table or a field with value **nil**. Therefore, next only considers fields with non-**nil** values. The order in which the indices are enumerated is not specified, even for numeric indices (to traverse a table in numeric order, use a numerical **for** or the function [foreachi](Functionforeachi.html)).

  

The behavior of **next** is undefined *if you change the table during the traversal."*

  
**Example**  

`  `

  
**Arguments**  

**\<tTable\>**: the table to traverse.  
**\<Index\>**: the index of the table element immediately prior to the table element to return. (may be a string or number; optional)

  
**Related Functions**  

[Function Reference](FunctionReference.html)

[foreachi](Functionforeachi.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/Functionnext?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/Functionnext/history "Click to view recent edits to this page") :: [2006-01-16 13:33:07](http://wiki.hw2.info/Functionnext/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/Functionnext/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0804 seconds
