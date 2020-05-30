Homeworld 2 : [FunctionaddCloud](FunctionaddCloud.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**addCloud(\<sObjName\>, \<sCloudType\>, \<tPosition\>, \<tColor\>, ?, \<fSize\>)**  
  
**Description**  

Adds a cloud to a ".level" file.

  
**Example**  

`addCloud("polySurface1", "Cloud_NoRes", {0.0, 0.0, 0.0}, {1, 1, 1, 1}, 0.0, 0.0)`

  
**Arguments**  

**\<sObjName\>**: name of the cloud.  
**\<sCloudType\>**: the type of cloud. Can be any of the following:  

"Cloud\_0"  
"Cloud\_NoRes"  
"Cloud\_NoRes2"  
"Cloud\_NoRes3"  

**\<tPosition\>**: a table containing the cloud's X, Z, and Y coordinates.  
**\<tColor\>**: a table containing the cloud's red, green, and blue color values, as well as its opacity (alpha). Color values must be a between 0 and 255. Opacity (alpha) must be a value between 0 and 1.  
**?**: dunno.  
**\<fSize\>**: the radius of the cloud.

  
**Notes**  

Colors are compounded when items overlap in the same locations. This intensifies the color effect. If you put two nebula's in the same location with different colors, the resulting color is a combination of the two with double the strength. -iron\_man123  
Clouds, dust clouds, and nebulae are only colored on the side that is lit by the local lighsources. Seen from the other side, they will appear to be black. -bobthedog

  
**Scope**  

  - [Level](ScopeLevel.html)

  
**Related Pages:**  

[FunctionReference](FunctionReference.html)

[Malignus's Mapping Tutorial](MappingTutorial.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionaddCloud?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionaddCloud/history "Click to view recent edits to this page") :: [2006-08-28 10:03:38](http://wiki.hw2.info/FunctionaddCloud/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionaddCloud/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0524 seconds
