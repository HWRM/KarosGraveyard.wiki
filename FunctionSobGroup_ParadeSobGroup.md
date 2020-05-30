Homeworld 2 : [FunctionSobGroup\_ParadeSobGroup](FunctionSobGroup_ParadeSobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_ParadeSobGroup(\<sSobGroupName\>, \<sSobGroupParadeRoundName\>, \<iParadeMode\>)**  
  
**Description**  

Makes all ships in \<sSobGroupName\> parade around either the first valid ship in \<sSobGroupParadeRoundName\> or the nearest ship (if \<sSobGroupParadeRoundName\> is invalid).

  
**Example**  

`SobGroup_ParadeSobGroup("Player0AdditionalShips", "Player0OriginalShips", 1)`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup that will be doing the parading.  
**\<sParadeRoundName\>**: the sobgroup to parade around.  
**\<iParadeMode\>**: 0 = normal, 1 = instant parade with hyperspace effects, 2 = instant parade withot hyperspace effects (make sure that the screen is black or that the camera is looking elsewhere).  
Note: for the instant modes, the squadrons will be ripped out of whatever they are doing, even if that activity normally can't be interrupted.  
Note: the instant modes cause damage to small ships.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Gametype Scope](ScopeGameType.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are 2 comments on this page. \[[Display comments](http://wiki.hw2.info/FunctionSobGroup_ParadeSobGroup?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_ParadeSobGroup/history "Click to view recent edits to this page") :: [2006-10-11 00:55:42](http://wiki.hw2.info/FunctionSobGroup_ParadeSobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_ParadeSobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0823 seconds
