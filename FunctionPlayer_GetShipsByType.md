Homeworld 2 : [FunctionPlayer\_GetShipsByType](FunctionPlayer_GetShipsByType.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Player\_GetShipsByType (\<iPlayerIndex\>, \<sShipType\>)**  
  
**Description**  

Creates a runtime [SobGroup](SobGroup.html) with only the ships of \<sShipType\> from \<iPlayerIndex\>. Returns only awake ships (ie not docked or in hyperspace).  
Note: it is the same function as [Player\_FillShipsByType](FunctionPlayer_FillShipsByType.html) except that it returns a runtime group. It is more convenient for issuing a complex query on a player's fleet (see second example). --SunTzu

  
**Examples**  

`sg_temp = Player_GetShipsByType (0, "hgn_interceptor")`  
`number_of_interceptors = SobGroup_Count(Player_GetShipsByType (0, "hgn_interceptor"))`

  
**Arguments**  

**\<iPlayerIndex\>:** the index number of the player.  
**\<sShipType\>:** the type of ship.

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionPlayer_GetShipsByType?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionPlayer_GetShipsByType/history "Click to view recent edits to this page") :: [2006-01-25 02:27:02](http://wiki.hw2.info/FunctionPlayer_GetShipsByType/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionPlayer_GetShipsByType/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0821 seconds
