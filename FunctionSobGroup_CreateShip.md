Homeworld 2 : [FunctionSobGroup\_CreateShip](FunctionSobGroup_CreateShip.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_CreateShip(\<sSobGroupName\>, \<sSquadronName\>)**  
  
**Description**  

Creates a \<sSquadronName\> in \<sSobGroupName\> and returns a runtime [SobGroup](SobGroup.html) containing the squadron.  
The squadron will exit the shiphold or hyperspace in, depending on its normal build behavior, as set in ship tuning.  
Note: this works only, if the original sobgroup contains a builder, e.g. a Mothership, Carrier or Shipyard. -Age2uN  
Note: if the sobgroup doesn't contain a builder, use **[SobGroup\_SpawnNewShipInSobGroup()](FunctionSobGroup_SpawnNewShipInSobGroup.html)** instead. -Mikail

  
**Example**  

`SobGroup_CreateShip("Player_Ships0", "vgr_lasercorvette")`  
This would add a Vaygr Laser corvette to the first player in the game (player 0).

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<sSquadronName\>**: the name of the squadron being created.

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_CreateShip?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_CreateShip/history "Click to view recent edits to this page") :: [2007-01-10 01:39:55](http://wiki.hw2.info/FunctionSobGroup_CreateShip/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_CreateShip/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0815 seconds
