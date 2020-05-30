Homeworld 2 : [FunctionsetWorldBoundsInner](FunctionsetWorldBoundsInner.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setWorldBoundsInner(\<tPosition\>, \<tDimensions\>)**  
  
**Description**  

Sets the size of the playing field centered around \<tPosition\> to the size specified using \<tDimensions\>.  
Note: while it is possible for ships to *exist* outside the playing area, it is not possible to *move* a ship outside this area.  
The dimensions set by this function also affect the size of compass world plane in the sensors manager.

  
**Example**  

`setWorldBoundsInner({0, 0, 0,}, {30724.5, 30724.5, 30724.5,})`

  
**Arguments**  

**\<tPosition\>**: a table containing the center coordinates of the playing space.  
**\<tDimensions\>**: a table, or vector, containing the dimensions of the map along each axis.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Level Scope](ScopeLevel.html)

[setWorldBoundsOuter](FunctionsetWorldBoundsOuter.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionsetWorldBoundsInner?show_comments=0)\]

Y is the 'up' vector, and the order of the coordinates is XYZ.

\-- [MiKail](MiKail.html) (2006-02-01 05:42:18)

[Page History](http://wiki.hw2.info/FunctionsetWorldBoundsInner/history "Click to view recent edits to this page") :: [2006-12-04 07:37:53](http://wiki.hw2.info/FunctionsetWorldBoundsInner/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetWorldBoundsInner/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [SunTzu](SunTzu.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0857 seconds
