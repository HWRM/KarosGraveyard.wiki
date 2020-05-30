Homeworld 2 : [FunctionaddCamera](FunctionaddCamera.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**addCamera(\<sCameraName\>, \<tTarget\>, \<tOrigin\>)**  
  
**Description**  

Adds a camera location to a ".level" file.

  
**Example**  

`addCamera("camera2", { -5347.623, 0, -5815.865, } , { -3735.116, 2199.638, -3459.261, })`

  
**Arguments**  

**\<sCameraName\>** : This is the name of the camera.  
**\<tTarget\>** : This is a table of X, Z, and Y coordinates for the point the camera will look at, otherwise known as the camera's target.  
**\<tOrigin\>** : This is a table of X, Z, and Y coordinates for the base point of the camera.

  
**Notes**  

I think these are called "C/V camera focal points". - Mikail  
I think you can only have a maximum of 20 (set in "camera.lua"). - Mikail

  
**Scope**  

  - [Level](ScopeLevel.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionaddCamera?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionaddCamera/history "Click to view recent edits to this page") :: [2005-07-02 03:32:20](http://wiki.hw2.info/FunctionaddCamera/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionaddCamera/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0678 seconds
