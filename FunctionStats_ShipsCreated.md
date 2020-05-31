**Homeworld Remastered Karos Graveyard** : [FunctionStats\_ShipsCreated](FunctionStats_ShipsCreated)

**Stats\_ShipsCreated(\<iPlayerIndex\>, \<iShipTypeNumber\>)**  
  
**Description**  

Returns the number of ships of type \<iShipTypeNumber\> ever created/built by player \<iPlayerIndex\>. The function seems to work with subsystems too.  
It's used in Mission 1 to determine when you've built Fighter Module and Interceptors/Bombers. [LuaDC](LuaDC) does not decompile it correctly. -[Grey\_Ghost](Grey_Ghost)

  
**Example**  

`Stats_ShipsCreated(g_playerID, GetShipId("Hgn_MS_Production_Fighter"))>=1`  
`Stats_ShipsCreated(g_playerID, GetShipId("Hgn_Interceptor"))>=5`

  
**Arguments**  

**\<iPlayerIndex\>:** the index number of the player.  
**\<iShipTypeNumber\>:** the index number of the ship type. It can be returned with [GetShipId](FunctionGetShipId)

  
**Scope**  

[GameType](GameType)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
