Homeworld 2 : [FunctionaddNebula](FunctionaddNebula.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**addNebula(\<sNebulaName\>, \<sNebulaType\>, \<tPosition\>, \<tColor\>, ?, \<fSize\>)**  
  
**Description**  

Adds a nebula to a ".level" file. These damage ships\!

  
**Example**  

`addNebula("MyNebula", "M11_Bentusi_Radiation", {0.0, 0.0, 0.0,}, {1, 1, 1, 1,}, 0.0, 0.0)`

  
**Arguments**  

**\<sNebulaName\>**: the name of the nebula.  
**\<sNebulaType\>**: the type of nebula. Can be any of the following:  

"M05\_DustCloud\_Nebula"  
"M05\_NebualDustCloud\_NoRes"  
"M05\_NebualDustCloud\_NoRes2"  
"M05\_NebualDustCloud\_NoRes3"  
"M07\_Foundry\_Radiation"  
"M08\_NoDamage\_Radiation"  
"M11\_Bentusi\_Debris"  
"M11\_Bentusi\_Radiation"  
"MP\_Bentusi\_Radiation"  
"Nebula01\_Cream"  
"Nebula01\_Teal"  
"Nebula\_0"  
"Nebula\_Hiding"  
"Radiation"  

**\<tPosition\>**: a table containing the nebula's X, Z, and Y coordinates.  
**\<tColor\>**: a table containing the nebula's red, green, and blue color values, as well as its opacity (alpha). Color values must be a between 0 and 255. Opacity (alpha) must be a value between 0 and 1.  
**?**: dunno.  
**\<fSize\>**: the size of the nebula.

  
**Notes**  

This function must be called from within the DetermChunk() function.

  
**Scope**  

  - [Level](ScopeLevel.html)

  
**Related Pages:**  

[FunctionReference](FunctionReference.html)

[Malignus's Mapping Tutorial](MappingTutorial.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionaddNebula?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionaddNebula/history "Click to view recent edits to this page") :: [2005-07-06 17:10:20](http://wiki.hw2.info/FunctionaddNebula/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionaddNebula/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0824 seconds
