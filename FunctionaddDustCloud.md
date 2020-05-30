Homeworld 2 : [FunctionaddDustCloud](FunctionaddDustCloud.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**addDustCloud(\<sObjName\>, \<sDustCloudType\>, \<tPosition\>, \<tColor\>, ?, \<fSize\>);**  
  
**Description**  

Adds a Dust Cloud to a ".level" file. These obscure sensors and can be charged with ion beams.

  
**Example**  

`addDustCloud("polySurface1", "DustCloud_NoRes", {0.0, 0.0, 0.0}, {1, 1, 1, 1}, 0.0, 0.0)`

  
**Arguments**  

**\<sObjName\>**: the name of the dust cloud object. Note: the name is for future use with [SobGroup\_AreAnySquadronsInsideDustCloud](FunctionSobGroup_AreAnySquadronsInsideDustCloud.html). If you add several dustclouds with the same name they are treated as a single dustcloud by this function.  
**\<sDustCloudType\>**: the type of Dust Cloud. May be any of the following:  

"DustCloud\_0"  
"DustCloud\_NoRes"  
"DustCloud\_NoRes\_M05"  
"DustCloud\_NoRes2"  
"DustCloud\_NoRes2\_M05"  
"DustCloud\_NoRes3"  
"DustCloud\_NoRes3\_M05"  
"DustCloud\_NoRes\_NoCharge"  
"DustCloud\_Teal"  

**\<tPosition\>**: a table containing the cloud's X, Z, and Y coordinates.  
**\<tColor\>**: a table containing the cloud's red, green, and blue color values, as well as its opacity (alpha). Color values must be a between 0 and 255. Opacity (alpha) must be a value between 0 and 1.  
**?**: dunno.  
**\<fSize\>**: the size of the cloud.

  
**Notes**  

Dust Clouds must be added to the DetermChunk() portion of the ".level" file.

  
**Scope**  

  - [Level](ScopeLevel.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Malignus's Mapping Tutorial](MappingTutorial.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionaddDustCloud?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionaddDustCloud/history "Click to view recent edits to this page") :: [2006-04-14 07:58:10](http://wiki.hw2.info/FunctionaddDustCloud/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionaddDustCloud/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0828 seconds
