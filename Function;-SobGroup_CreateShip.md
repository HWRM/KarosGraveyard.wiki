**SobGroup_CreateShip(\<sSobGroupName\>, \<sSquadronName\>)**  
  
#### Description

Creates a \<sSquadronName\> in \<sSobGroupName\> and returns a runtime [SobGroup](Dictionary;-SobGroup) containing the squadron.  
The squadron will exit the shiphold or hyperspace in, depending on its normal build behavior, as set in ship tuning.  
Note: this works only, if the original sobgroup contains a builder, e.g. a Mothership, Carrier or Shipyard. -Age2uN  
Note: if the sobgroup doesn't contain a builder, use **[SobGroup_SpawnNewShipInSobGroup()](Function;-SobGroup_SpawnNewShipInSobGroup)** instead. -Mikali

  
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
