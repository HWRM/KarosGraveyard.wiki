Homeworld 2 : [FunctionsetWorldBoundsOuter](FunctionsetWorldBoundsOuter.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setWorldBoundsOuter(\<tPosition\>, \<tDimensions\>)**  
  
**Description**  

Defines the area in which the camera may be moved using camera panning. The area is centered around \<tPosition\>, and is scaled along each axis by the vector \<tDimensions\>.  
Notes: It seems to be automatically adjusted to match the inner bounds until a certain size. I don't know if this function has other effects. -SunTzu

  
**Example**  

`setWorldBoundsOuter({0, 0, 0,}, {35724.5, 35724.5, 35724.5,})`

  
**Arguments**  

**\<tPosition\>**: a table containing the center coordinates of the playing space.  
**\<tDimensions\>**: a table, or vector, containing the dimensions of the area along each axis.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Level](ScopeLevel.html)

[setWorldBoundsInner](FunctionsetWorldBoundsInner.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionsetWorldBoundsOuter?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionsetWorldBoundsOuter/history "Click to view recent edits to this page") :: [2006-02-01 05:47:57](http://wiki.hw2.info/FunctionsetWorldBoundsOuter/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetWorldBoundsOuter/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [SunTzu](SunTzu.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0807 seconds
