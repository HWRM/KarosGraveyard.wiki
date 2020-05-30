Homeworld 2 : [FunctionSobGroup\_InWorldBound](FunctionSobGroup_InWorldBound.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_InWorldBound(\<sSobGroupName\>, \<iBoundaries\>)**  
  
**Description**  

Returns true if all ships of \<sSobGroupName\> are within the world boundaries; depending on the \<iBoundaries\> settings, the function considers inner boundaries or outer boundaries. Note: inactive ships are not considered.

  
**Example**  

`if SobGroup_InWorldBound(missilesAccelerated[i], 1) == 0 then` ... code ... `end`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<iBoundaries\>**: 0 = outer boundaries, 1 = inner boundaries.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_InWorldBound?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_InWorldBound/history "Click to view recent edits to this page") :: [2006-01-28 12:04:36](http://wiki.hw2.info/FunctionSobGroup_InWorldBound/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_InWorldBound/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0772 seconds
