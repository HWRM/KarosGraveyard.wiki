Homeworld 2 : [FunctionPlayer\_InstantDockAndParade](FunctionPlayer_InstantDockAndParade.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Player\_InstantDockAndParade(\<iPlayerIndex\>, \<sSobGroupName\>, \<bUseHyperspaceEffect\>)**  
  
**Description**  

Makes the player's fleet instantly dock (or parade, if they can't dock) with the first ship in \<sSobGroupName\>.  
Note: this function temporarily overrides the default launching behavior for ships that enter the shiphold: you will have to manually order the ships (or use the [SobGroup\_Launch](FunctionSobGroup_Launch.html) function) to force them to exit the shiphold.

  
**Example**  

`Player_InstantDockAndParade( 0, "PlayerMothership", 0 )`

  
**Arguments**  

**\<iPlayerIndex\>:** the index number of the player.  
**\<sSobGroupName\>:** the name of the sobgroup.  
**\<bUseHyperspaceEffect\>:** enable/disable the hyperspace effect.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Gametype Scope](ScopeGameType.html)

[SobGroup\_Launch](FunctionSobGroup_Launch.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionPlayer_InstantDockAndParade?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionPlayer_InstantDockAndParade/history "Click to view recent edits to this page") :: [2006-09-12 07:58:30](http://wiki.hw2.info/FunctionPlayer_InstantDockAndParade/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionPlayer_InstantDockAndParade/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0848 seconds
