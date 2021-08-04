**SobGroup_CreateShip(\<sSobGroupName\>, \<sSquadronName\>)**  
  
#### Description

Creates a \<sSquadronName\> in \<sSobGroupName\> and returns a runtime [SobGroup](Dictionary;-SobGroup) containing the squadron.  
The squadron will exit the shiphold or hyperspace in, depending on its normal build behavior, as set in ship tuning.
  
**Importantly**, this function only works if the spawner group contains a ship with a shiphold. In the case where a shiphold is present, but can't accomodate the type of ship(s) being spawned, the ship will simply appear instantly in the next available default parade position.

Note: if the sobgroup doesn't contain a builder, use **[SobGroup_SpawnNewShipInSobGroup()](Function;-SobGroup_SpawnNewShipInSobGroup)** instead.
  
#### Example

`SobGroup_CreateShip("Player_Ships0", "vgr_lasercorvette")`  
This would add a Vaygr Laser corvette to the first player in the game (player 0).

  
#### Arguments

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<sSquadronName\>**: the name of the squadron being created.

  
#### Scope
  
  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
