**Homeworld Remastered Karos Graveyard** : [FunctionGetShipId](FunctionGetShipId)

**GetShipId(\<sShipType\>)**  
  
**Description**  

Returns the identifying number of \<sShipType\>.  
Note: Returns the number, `3437363409`, if the given ship type does not exist. -Grey\_Ghost

  
**Example**  

`if (Stats_ShipsCreated(g_playerID, GetShipId("Hgn_Interceptor")) >= 5) then`  

`...code...`  

`end`  
Note: this is it being used in Mission 1 to determine if you've built at least 1 Squadron interceptors. -Grey\_Ghost

  
**Arguments**  

**\<sShipType\>**: the type of ship.

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
