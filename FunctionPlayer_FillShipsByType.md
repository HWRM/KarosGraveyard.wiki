Homeworld 2 : [FunctionPlayer\_FillShipsByType](FunctionPlayer_FillShipsByType.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Player\_FillShipsByType(\<sSobGroupNameOut\>, \<iPlayerIndex\>, \<sShipType\>)**  
  
**Description**  

Fills \<sSobGroupNameOut\> with only those ships of type \<sShipType\> that are active and belong to \<iPlayerIndex\>.  
Note: inactive ships (e.g., ships that are in hyperspace or docked) are ignored by this function. Use [Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping](FunctionPlayer_GetNumberOfSquadronsOfTypeAwakeOrSleeping.html) to count the number of ships, regardless of whether they are active or inactive.  
Note: the sobgroup is cleared each time the function is called: i.e., the sobgroup is emptied before being filled again with all ships of \<sShipType\>.  
Note: \<sSobGroupNameOut\> must be created before the function is called.

  
**Example** *(from the HW Classic Mod)*  

`Player_FillShipsByType("CrateMothership", 0, "Vgr_Mothership")`

  
**Arguments**  

**\<sSobGroupNameOut\>**: the name of the sobgroup to place ships into.  
**\<iPlayerIndex\>**: the index number of the player.  
**\<sShipType\>**: the type of ship.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping](FunctionPlayer_GetNumberOfSquadronsOfTypeAwakeOrSleeping.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionPlayer_FillShipsByType?show_comments=0)\]

Clarified the description and added that docked ships are ignored by the function.

\-- [SunTzu](SunTzu.html) (2006-01-14 06:23:06)

I'm guessing that inactive ships includes ships that are in hyperspace.

\-- [MiKail](MiKail.html) (2006-01-15 07:28:07)

Docked ships seem to be ignored by many functions. I sure do wish there was a command just like this that filled a [SobGroup](SobGroup.html) with inactive(docked) ships.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-11 06:54:51)

There is such a function: sobgroup\_getsobgroupdockedwithgroup

\-- [SunTzu](SunTzu.html) (2006-06-16 14:42:53)

That isn't like this command. I was mainly referring to the \<iPlayerIndex\> use.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-17 12:25:48)

Well, just do this: SobGroup\_GetSobGroupDockedWithGroup(\<[SobgroupOut](http://wiki.hw2.info/SobgroupOut/edit "Create this page")\>, "Player\_Ships"..iIndexPlayer)\<br /\>  
AFAIK many Player\_ functions are the same as SobGroup\_ functions used with Player\_Ships..iPlayerIndex

\-- [SunTzu](SunTzu.html) (2006-06-19 04:17:46)

Sure, but who cares when you want to get the ships docked with Player\_Ships? :P

\-- [SunTzu](SunTzu.html) (2006-06-19 07:18:47)

Heh, I read that backwards. 8P Your right, but unfortunately it still doesn't do what I want. I specifically want the ability to get the sleeping ships of \<iPlayerIndex\> in \<sSobGroupName\> into \<sSobGroupNameOut\>.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-19 08:16:40)

I don't know what you want to do exactly, but you can emulate the function above for docked ships this way: SobGroup\_GetSobGroupDockedWithGroup("Player\_Ships"..\<iPlayerIndex\>, "tempGroup"); SobGroup\_FillShipsByType("[SobGroupOut](http://wiki.hw2.info/SobGroupOut/edit "Create this page")", "tempGroup", \<sShipType\>)

\-- [SunTzu](SunTzu.html) (2006-06-19 10:52:24)

I want to fill a [SobGroup](SobGroup.html) from the [SobGroup](SobGroup.html) made with SobGroup\_GetSobGroupDockedWithGroup, with ships belonging to a **different** \<iPlayerIndex\>. I don't think it's possible though, I know of no function that just puts sleeping or all (awake & sleeping) ships belonging to a player in a [SobGroup](SobGroup.html). If there was I could run SobGroup\_FillCompare or whatever.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-19 12:16:54)

Actually what would really be ideal is a way to count inactive squadrons(not ships) inside a specific [SobGroup](SobGroup.html).

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-22 08:13:06)

Since `"Player_Ships"..iPlayerIndex` only contains active ships, you could use something like the following:\<br /\>  
`SobGroup_FillSubstract(sSobGroupNameOut, sSobGroupName, "Player_Ships"..iPlayerIndex)`

\-- [MiKail](MiKail.html) (2006-06-22 23:26:53)

Er.. wouldn't all the ships in sSobGroupName would fill sSobGroupNameOut regardless of which "Player\_Ships"..iPlayerIndex I used, because none of them are in any "Player\_Ships"..iPlayerIndex's.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-23 09:46:06)

Try using *English* grammar.

\-- [MiKail](MiKail.html) (2006-07-03 01:19:12)

Are you referring to that extra **would**? Geez...

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-07-07 11:57:16)

'Will' is an important verb.

\-- [MiKail](MiKail.html) (2006-07-18 01:31:39)

[Page History](http://wiki.hw2.info/FunctionPlayer_FillShipsByType/history "Click to view recent edits to this page") :: [2006-02-03 11:25:20](http://wiki.hw2.info/FunctionPlayer_FillShipsByType/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionPlayer_FillShipsByType/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1669 seconds
