**Homeworld Remastered Karos Graveyard** : [FunctionSobGroup\_AllowPassiveActionsAlways](FunctionSobGroup_AllowPassiveActionsAlways)

**SobGroup\_AllowPassiveActionsAlways(\<sSobGroupName\>, \<bSet\>)**  
  
**Description**  

Overrides the game logic and allows passive actions (such as docking, launching or building ships) for all ships in \<sSobGroupName\>, even in hyperspace.  
Note: not really a good idea. Used in Level 1 to enable docking on the mothership when it is docked with tanis.

  
**Example**  

`SobGroup_AllowPassiveActionsAlways("Mothership", 1)`

  
**Arguments**  

**\<sSobGroupName\>:** the name of the sobgroup.  
**\<bSet\>:** 0 is disable, 1 is enable.

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
