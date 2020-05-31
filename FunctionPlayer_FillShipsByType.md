**Homeworld Remastered Karos Graveyard** : [FunctionPlayer\_FillShipsByType](FunctionPlayer_FillShipsByType)

**Player\_FillShipsByType(\<sSobGroupNameOut\>, \<iPlayerIndex\>, \<sShipType\>)**  
  
**Description**  

Fills \<sSobGroupNameOut\> with only those ships of type \<sShipType\> that are active and belong to \<iPlayerIndex\>.  
Note: inactive ships (e.g., ships that are in hyperspace or docked) are ignored by this function. Use [Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping](FunctionPlayer_GetNumberOfSquadronsOfTypeAwakeOrSleeping) to count the number of ships, regardless of whether they are active or inactive.  
Note: the sobgroup is cleared each time the function is called: i.e., the sobgroup is emptied before being filled again with all ships of \<sShipType\>.  
Note: \<sSobGroupNameOut\> must be created before the function is called.

  
**Example** *(from the HW Classic Mod)*  

`Player_FillShipsByType("CrateMothership", 0, "Vgr_Mothership")`

  
**Arguments**  

**\<sSobGroupNameOut\>**: the name of the sobgroup to place ships into.  
**\<iPlayerIndex\>**: the index number of the player.  
**\<sShipType\>**: the type of ship.

  
**Related Pages:**  

[Function Reference](FunctionReference)

[Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping](FunctionPlayer_GetNumberOfSquadronsOfTypeAwakeOrSleeping)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

Clarified the description and added that docked ships are ignored by the function.

\-- [SunTzu](SunTzu) (2006-01-14 06:23:06)

I'm guessing that inactive ships includes ships that are in hyperspace.

\-- [MiKail](MiKail) (2006-01-15 07:28:07)

Docked ships seem to be ignored by many functions. I sure do wish there was a command just like this that filled a [SobGroup](SobGroup) with inactive(docked) ships.

\-- [GreyGhost](GreyGhost) (2006-06-11 06:54:51)

There is such a function: sobgroup\_getsobgroupdockedwithgroup

\-- [SunTzu](SunTzu) (2006-06-16 14:42:53)

That isn't like this command. I was mainly referring to the \<iPlayerIndex\> use.

\-- [GreyGhost](GreyGhost) (2006-06-17 12:25:48)

Well, just do this: SobGroup\_GetSobGroupDockedWithGroup(\<[SobgroupOut](SobgroupOut)\>, "Player\_Ships"..iIndexPlayer)\<br /\>  
AFAIK many Player\_ functions are the same as SobGroup\_ functions used with Player\_Ships..iPlayerIndex

\-- [SunTzu](SunTzu) (2006-06-19 04:17:46)

Sure, but who cares when you want to get the ships docked with Player\_Ships? :P

\-- [SunTzu](SunTzu) (2006-06-19 07:18:47)

Heh, I read that backwards. 8P Your right, but unfortunately it still doesn't do what I want. I specifically want the ability to get the sleeping ships of \<iPlayerIndex\> in \<sSobGroupName\> into \<sSobGroupNameOut\>.

\-- [GreyGhost](GreyGhost) (2006-06-19 08:16:40)

I don't know what you want to do exactly, but you can emulate the function above for docked ships this way: SobGroup\_GetSobGroupDockedWithGroup("Player\_Ships"..\<iPlayerIndex\>, "tempGroup"); SobGroup\_FillShipsByType("[SobGroupOut](SobGroupOut)", "tempGroup", \<sShipType\>)

\-- [SunTzu](SunTzu) (2006-06-19 10:52:24)

I want to fill a [SobGroup](SobGroup) from the [SobGroup](SobGroup) made with SobGroup\_GetSobGroupDockedWithGroup, with ships belonging to a **different** \<iPlayerIndex\>. I don't think it's possible though, I know of no function that just puts sleeping or all (awake & sleeping) ships belonging to a player in a [SobGroup](SobGroup). If there was I could run SobGroup\_FillCompare or whatever.

\-- [GreyGhost](GreyGhost) (2006-06-19 12:16:54)

Actually what would really be ideal is a way to count inactive squadrons(not ships) inside a specific [SobGroup](SobGroup).

\-- [GreyGhost](GreyGhost) (2006-06-22 08:13:06)

Since `"Player_Ships"..iPlayerIndex` only contains active ships, you could use something like the following:\<br /\>  
`SobGroup_FillSubstract(sSobGroupNameOut, sSobGroupName, "Player_Ships"..iPlayerIndex)`

\-- [MiKail](MiKail) (2006-06-22 23:26:53)

Er.. wouldn't all the ships in sSobGroupName would fill sSobGroupNameOut regardless of which "Player\_Ships"..iPlayerIndex I used, because none of them are in any "Player\_Ships"..iPlayerIndex's.

\-- [GreyGhost](GreyGhost) (2006-06-23 09:46:06)

Try using *English* grammar.

\-- [MiKail](MiKail) (2006-07-03 01:19:12)

Are you referring to that extra **would**? Geez...

\-- [GreyGhost](GreyGhost) (2006-07-07 11:57:16)

'Will' is an important verb.

\-- [MiKail](MiKail) (2006-07-18 01:31:39)

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
