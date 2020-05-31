**Homeworld Remastered Karos Graveyard** : [FunctionPing\_AddSobGroup](FunctionPing_AddSobGroup)

**Ping\_AddSobGroup(\<sPingName\>, \<sTemplateName\>, \<sSobGroupName\>)**  
  
**Description**  

Adds \<sPingName\> to \<sSobGroupName\> using \<sTemplateName\>.  
Returns the index number of the ping for later use.

  
**Example**  

`ping_communications_station_id = Ping_AddSobGroup(ping_communications_station, "anomaly", "Communications_Station")`

  
**Arguments**  

**\<sPingName\>**: can be a raw string or a localization ID.  
**\<sTemplateName\>**: the name of the ping's luaconfig table in "data/ui/pings/pings.lua". Valid templates are "objective", "anomaly", and "hyperspaceIn".  
**\<sSobGroupName\>:** the name of the sobgroup.

  
**Scope**  

- [Gamerule](ScopeGameType)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
