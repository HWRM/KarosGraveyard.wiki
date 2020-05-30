Homeworld 2 : [FunctionSobGroup\_DockSobGroup](FunctionSobGroup_DockSobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_DockSobGroup(\<sSobGroupName\>, \<sSobGroupDockToName\>)**  
  
**Description**  

Makes \<sSobGroupName\> dock with \<sSobGroupDockToName\>. Note: if several ships within \<sSobGroupDockToName\> have shipholds, the closest will be selected even if it is already busy (unlike the 'dock' command from UI).

  
**Example**  

`SobGroup_DockSobGroup( "Player_Ships0", "Mothership")`

  
**Arguments**  

**\<sSobGroupName\>, \<sSobGroupDockToName\>**: the names of the sobgroups.

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionSobGroup_DockSobGroup?show_comments=0)\]

From my experience with this function, not only does it send all \<sSobGroupName\> to the closest \<sSobGroupDockToName\> even if it's [ShipHold](http://wiki.hw2.info/ShipHold/edit "Create this page") is full, but will actually overload the \<sSobGroupDockToName\>. Example: I once saw a [BattleCruiser](http://wiki.hw2.info/BattleCruiser/edit "Create this page") repairing 12 [StrikeCraft](http://wiki.hw2.info/StrikeCraft/edit "Create this page") even though it's max capacity was 5.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-08 11:44:49)

True, but to my knowledge the same happens with the UI dock command: the damaged squadrons remain in excess of the carrier capacity.

\-- [SunTzu](SunTzu.html) (2006-06-08 12:26:50)

When I say repairing 12 [StrikeCraft](http://wiki.hw2.info/StrikeCraft/edit "Create this page") I mean all at the same time. Not waiting outside for a slot to free up.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-08 20:03:08)

Yes, this happens during normal gameplay, as well. I guess it could be considered a bug.

\-- [MiKail](MiKail.html) (2006-07-03 01:27:52)

I just assumed the game didn't allow this nomally, but I know now that I was wrong. The dock procedure is apparently pretty simple. The buggy part about it is each **new docked ship** becomes the main repair focus for that ship. So if you have 5 ships docked in a Battlecruiser one of which is just about to finish repairing, it stops getting repaired if more ships dock.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-07-06 15:32:32)

I never noticed that.

\-- [MiKail](MiKail.html) (2006-07-18 01:27:44)

The real "bug" with this function is that it sends the squadron to the nearest carrier no matter what, whereas the dock order given by UI selects the carrier on the basis of distance -and- available ship hold.

\-- [SunTzu](SunTzu.html) (2006-08-17 11:00:50)

[Page History](http://wiki.hw2.info/FunctionSobGroup_DockSobGroup/history "Click to view recent edits to this page") :: [2006-01-27 13:29:35](http://wiki.hw2.info/FunctionSobGroup_DockSobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_DockSobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1202 seconds
