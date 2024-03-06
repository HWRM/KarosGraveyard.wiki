**Ping_AddSobGroup(\<sPingName\>, \<sTemplateName\>, \<sSobGroupName\>)**  
  
#### Description

Adds \<sPingName\> to \<sSobGroupName\> using \<sTemplateName\>.  
Returns the index number of the ping for later use.

  
#### Example

`ping_communications_station_id = Ping_AddSobGroup(ping_communications_station, "anomaly", "Communications_Station")`

  
#### Arguments

**\<sPingName\>**: can be a raw string or a localization ID.  
**\<sTemplateName\>**: the name of the ping's luaconfig table in "data/ui/pings/pings.lua". Valid stock templates are "objective", "anomaly", "battle", "damage", "newShip", "circleandarrows", 'objectiveandarrows', "hyperspaceIn", and "hyperspaceOut".
**\<sSobGroupName\>:** the name of the sobgroup.

  
#### Scope

- [Gamerule](Scope;-GameType)

  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
