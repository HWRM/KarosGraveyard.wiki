**Player_GetShipsByType (\<iPlayerIndex\>, \<sShipType\>)**  
  
#### Description

Creates a runtime [SobGroup](Dictionary;-SobGroup) with only the ships of \<sShipType\> from \<iPlayerIndex\>. Returns only awake ships (ie not docked or in hyperspace).  
Note: it is the same function as [Player_FillShipsByType](Function;-Player_FillShipsByType) except that it returns a runtime group. It is more convenient for issuing a complex query on a player's fleet (see second example). --SunTzu

  
#### Example

`sg_temp = Player_GetShipsByType (0, "hgn_interceptor")`  
`number_of_interceptors = SobGroup_Count(Player_GetShipsByType (0, "hgn_interceptor"))`

  
#### Arguments

**\<iPlayerIndex\>:** the index number of the player.  
**\<sShipType\>:** the type of ship.

  
#### Scope
  
  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
