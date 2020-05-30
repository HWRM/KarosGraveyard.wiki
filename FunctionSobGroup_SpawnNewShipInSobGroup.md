Homeworld 2 : [FunctionSobGroup\_SpawnNewShipInSobGroup](FunctionSobGroup_SpawnNewShipInSobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_SpawnNewShipInSobGroup(\<iPlayerIndex\>, \<sShipType\>, \<sSquadronName\>, \<sSobGroupToAddToName\>, \<sVolumeName\>)**  
  
**Description**  

Creates a \<sShipType\> named \<sSquadronName\>, places it in the middle of \<sVolumeName\>, adds it to \<sSobGroupToAddToName\>, and gives it to \<iPlayerIndex\>.  
Note: any type of ship may be spawned, unlike [SobGroup\_CreateShip](FunctionSobGroup_CreateShip.html).

  
**Example** (from the HW Classic Mod)  

`SobGroup_SpawnNewShipInSobGroup(0, "Hgn_Intercepter", "NewCrateShip", "Player_Ships0", "CrateDetectVolume0")`

  
**Arguments**  

**\<iPlayerIndex\>**: the player who the ship will belong to.  
**\<sShipType\>**: the type of ship being spawned.  
**\<sSquadronName\>**: the name of the squadron being spawned.  
**\<sSobGroupToAddToName\>**: the name of the sobgroup the ship will be added to.  
**\<sVolumeName\>**: the name of the volume the ship will spawn into.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

[Scope: Gametype](ScopeGameType.html)

[Function: SobGroup\_CreateShip](FunctionSobGroup_CreateShip.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_SpawnNewShipInSobGroup?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_SpawnNewShipInSobGroup/history "Click to view recent edits to this page") :: [2006-07-18 01:18:26](http://wiki.hw2.info/FunctionSobGroup_SpawnNewShipInSobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_SpawnNewShipInSobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0836 seconds
