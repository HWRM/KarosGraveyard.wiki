Homeworld 2 : [FunctionLoadModel](FunctionLoadModel.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**LoadModel(\<rNewObjectType\>, \<bEnable\>)**  
  
**Description**  

Tells the game to load a HOD file with the same name and in the same directory as the ship file.  
Use [LoadSharedModel](FunctionLoadSharedModel.html) to load a HOD file from another ship.  
According to [this post](http://forums.relicnews.com/showthread.php?p=2164843#post2164843)![http://forums.relicnews.com/showthread.php?p=2164843\#post2164843](http://wiki.hw2.info/images/url.png), this function needs to appear near the end of the .ship file or else docking paths get screwed up.

  
**Example**  

`LoadModel(NewShipType, 1)`

  
**Arguments**  

**\<rNewObjectType\>:** the type of object being loaded (ship, resource, etc.).  
**\<bEnable\>:** 0 = false, 1 = true.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Object Scope](ScopeObject.html)

[LoadSharedModel](FunctionLoadSharedModel.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionLoadModel?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionLoadModel/history "Click to view recent edits to this page") :: [2007-02-27 15:38:52](http://wiki.hw2.info/FunctionLoadModel/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionLoadModel/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0839 seconds
