Homeworld 2 : [FunctionLoadSharedModel](FunctionLoadSharedModel.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**LoadSharedModel(\<rNewObjectType\>, \<sObjectToShareModelWith\>)**  
  
**Description** (information adapted from "ShipTuning.xls")  

Indicates the object-model this object will reuse.  
For example, the "Hgn\_AssaultCorvetteElite" may reuse the model from the "Hgn\_AssaultCorvette". In this case, clear the blank argument in the *Model Loading* section and set the \<sObjectToShareModelWith\> argument to "Hgn\_AssaultCorvette".  
Note: only objects of the same type may share models (e.g., ships can only share models with other ships, and asteroids can only share models with other asteroids).  
Note: this doesn't seem to work with subsystems.  
Note: according to [this post](http://forums.relicnews.com/showthread.php?p=2164843#post2164843)![http://forums.relicnews.com/showthread.php?p=2164843\#post2164843](http://wiki.hw2.info/images/url.png), this function needs to appear near the end of the .ship file or else docking paths get screwed up.

  
**Example**  

`LoadSharedModel(NewShipType, "Hgn_AssaultCorvette")`

  
**Arguments**  

**\<rNewObjectType\>:** the type of object being modified (ship, resource, etc.).  
**\<sObjectToShareModelWith\>:** the name of the object to borrow the model from.

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionLoadSharedModel?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionLoadSharedModel/history "Click to view recent edits to this page") :: [2007-02-27 15:40:50](http://wiki.hw2.info/FunctionLoadSharedModel/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionLoadSharedModel/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0784 seconds
