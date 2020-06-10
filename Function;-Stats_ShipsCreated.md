**Stats_ShipsCreated(\<iPlayerIndex\>, \<iShipTypeNumber\>)**  
  
#### Description

Returns the number of ships of type \<iShipTypeNumber\> ever created/built by player \<iPlayerIndex\>. The function seems to work with subsystems too.  
It's used in Mission 1 to determine when you've built Fighter Module and Interceptors/Bombers. LuaDC does not decompile it correctly. -[Grey_Ghost](Grey_Ghost)

  
#### Example

`Stats_ShipsCreated(g_playerID, GetShipId("Hgn_MS_Production_Fighter"))>=1`  
`Stats_ShipsCreated(g_playerID, GetShipId("Hgn_Interceptor"))>=5`

  
#### Arguments

**\<iPlayerIndex\>:** the index number of the player.  
**\<iShipTypeNumber\>:** the index number of the ship type. It can be returned with [GetShipId](Function;-GetShipId)

  
#### Scope

[GameType](Scope;-GameType)

  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
