**Homeworld Remastered Karos Graveyard** : [FunctionPing\_AddPoint](FunctionPing_AddPoint)

**Ping\_AddPoint(\<sPingName\>, \<sTemplateName\>, \<sVolumeName\>)**  
  
**Description**  

Adds \<sPingName\> to \<sVolumeName\> using \<sTemplateName\>.  
Returns the index number of the ping for later use.

  
**Example**  

`ping_carrierExitPoint_id = Ping_AddPoint( ping_carrierExitPoint, "anomaly", "CarrierFleeSphere" )`

  
**Arguments**  

**\<sPingName\>**: can be a raw string or a localization ID.  
**\<sTemplateName\>**: the name of the ping's luaconfig table in "data/ui/pings/pings.lua". Valid templates are "objective", "anomaly", and "hyperspaceIn".  
**\<sVolumeName\>:** the name of the volume.

  
**Scope**  

- [Gamerule](ScopeGameType)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
