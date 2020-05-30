Homeworld 2 : [FunctionPlayer\_FillProximitySobGroup](FunctionPlayer_FillProximitySobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Player\_FillProximitySobGroup(\<sSobGroupNameOut\>, \<iPlayerIndex\>, \<sSobGroupName\>, \<fDistance\>)**  
  
**Description**  

Puts all active ships belonging to \<iPlayerIndex\> that are within \<fDistance\> of \<sSobGroupName\> into \<sSobGroupNameOut\>.  
Returns true if there is at least one ship in \<sSobGroupNameOut\>; false if there is none.  
Note: if sSobGroupName belongs to iPlayerIndex, it is put in sSobGroupNameOut. --SunTzu

  
**Examples**  

`Player_FillProximitySobGroup("tempSobGroup", 0, "Patrol"..i, 5000)`  
`if (Player_FillProximitySobGroup("tempSobGroup", 0, "EnemyCarrier", 5000) == 1) then`  

`...code...`  

`end`

  
**Arguments**  

**\<sSobGroupNameOut\>:** the name of the sobgroup to place ships into. This sobgroup must be created before the function is called.  
**\<iPlayerIndex\>:** the index number of the player.  
**\<sSobGroupName\>:** the name of the sobgroup to check the distance against.  
**\<fDistance\>:** the distance (radius) from \<sSobGroupName\> that ships must lie within.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Gametype Scope](ScopeGameType.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionPlayer_FillProximitySobGroup?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionPlayer_FillProximitySobGroup/history "Click to view recent edits to this page") :: [2006-08-20 13:16:29](http://wiki.hw2.info/FunctionPlayer_FillProximitySobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionPlayer_FillProximitySobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0857 seconds
