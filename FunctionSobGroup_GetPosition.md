Homeworld 2 : [FunctionSobGroup\_GetPosition](FunctionSobGroup_GetPosition.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_GetPosition(\<sSobGroupName\>)**  
  
**Description**  

Gets the position of \<sSobGroupName\>.  
Returns a table consisting of the sobgroup's X, Y, and Z coordinates (in that order).

  
**Example**  

`sob_position = SobGroup_GetPosition("sg_mygroup")`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Definition: handedness](DictionaryHandedness.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionSobGroup_GetPosition?show_comments=0)\]

Coordinates are returned in XYZ order. It's the handedness of the coordinate system that is backwards when compared to many other programs, not the order in which the coordinate values are stored in tables.

\-- [MiKail](MiKail.html) (2007-01-10 01:46:22)

Starting with, using the example on the page, sob\_position\[1\] to ..\[3\]

\-- Mostly\_harmless (2007-01-29 10:28:19)

[Page History](http://wiki.hw2.info/FunctionSobGroup_GetPosition/history "Click to view recent edits to this page") :: [2007-03-03 00:39:17](http://wiki.hw2.info/FunctionSobGroup_GetPosition/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_GetPosition/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [NickersonM](NickersonM.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0844 seconds
