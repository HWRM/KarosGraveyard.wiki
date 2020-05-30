Homeworld 2 : [FunctionSobGroup\_FillProximitySobGroup](FunctionSobGroup_FillProximitySobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_FillProximitySobGroup(\<sSobGroupOut\>, \<sSobGroupName\>, \<sSobGroupProximityOf\>, \<fRadius\>)**  
  
**Description**  

Fills \<sSobGroupOut\> with all ships in \<sSobGroupName\> that are within a distance of \<fRadius\> from \<sSobGroupProximityOf\>.  
Returns true if any ships fall within this radius.  
Note: the average position of ships in \<sSobGroupProximityOf\> is used when calculating distances.  
Note: if \<sSobGroupProximityOf\> is part of \<sSobGroupName\>, it will be put in \<sSobGroupOut\>.  
Note: docked ships are put in \<sSobGroupOut\> if their carrier is within radius.  
Note: \<sSobGroupOut\> must already have been created before this function may be called.

  
**Example**  

`SobGroup_FillProximitySobGroup("TempSob", "Universe_TeamShips1", "AttackerSob2", 3000)`

  
**Arguments**  

**\<sSobGroupOut\>**: the sobgroup that ships will be added to.  
**\<sSobGroupName\>**: the sobgroup that ships will be taken from.  
**\<sSobGroupProximityOf\>**: the sobgroup that ships must be within a radius of.  
**\<fRadius\>**: the distance that ships must be from \<sSobGroupProximityOf\>.

  
**Related Pages:**  

[FunctionReference](FunctionReference.html)

[Gametype Scope](ScopeGameType.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_FillProximitySobGroup?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_FillProximitySobGroup/history "Click to view recent edits to this page") :: [2006-02-01 05:29:28](http://wiki.hw2.info/FunctionSobGroup_FillProximitySobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_FillProximitySobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0828 seconds
