Homeworld 2 : [FunctionPlayer\_FillSobGroupInVolume](FunctionPlayer_FillSobGroupInVolume.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Player\_FillSobGroupInVolume(\<sSobGroupNameOut\>, \<iPlayerIndex\>, \<sVolumeName\>)**  
  
**Description**  

Puts all ships belonging to \<iPlayerIndex\> into \<sSobGroupNameOut\> if they are within \<sVolumeName\>. Note: unlike [SobGroup\_FillSobGroupInVolume](FunctionSobGroup_FillSobGroupInVolume.html), the function does not seem to return a boolean indicating whether \<sSobGroupNameOut\> is empty or not -[SunTzu](SunTzu.html)  
Note: Sleeping ships, such as those docked within a ship in the Volume, are **not** added to *\<sSobGroupNameOut\>* -Grey\_Ghost

  
**Example**  

`Player_FillSobGroupInVolume("VaygrShipsInProbeRange", 1, "ProbeVol"..i)`

  
**Arguments**  

**\<sSobGroupNameOut\>:** the name of the sobgroup to place ships into.  
**\<iPlayerIndex\>:** the index number of the player.  
**\<sVolumeName\>:** the name of the volume.

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionPlayer_FillSobGroupInVolume?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionPlayer_FillSobGroupInVolume/history "Click to view recent edits to this page") :: [2006-06-11 02:28:43](http://wiki.hw2.info/FunctionPlayer_FillSobGroupInVolume/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionPlayer_FillSobGroupInVolume/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0814 seconds
