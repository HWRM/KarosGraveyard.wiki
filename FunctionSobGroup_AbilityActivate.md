**Homeworld Remastered Karos Graveyard** : [FunctionSobGroup\_AbilityActivate](FunctionSobGroup_AbilityActivate)

**SobGroup\_AbilityActivate(\<sSobGroupName\>, \<iAbilityIndex\>, \<bActivate\>)**  
  
**Description**  

Enables/disables \<iAbility\> for all the ships in \<sSobGroupName\>.  
Note: only works if the ship has the ability.

  
**Example**  

`SobGroup_AbilityActivate("Mothership", AB_Dock, 0)`

  
**Arguments**  

**\<sSobGroupName\>:** the name of the [SobGroup](SobGroup).  
**\<iAbilityIndex\>:** the index number of the ability. See [SobGroup\_CanDoAbility](FunctionSobGroup_CanDoAbility) for a list of abilities  
**\<bActivate\>:** 0 is disable, 1 is enable.

  
**Scope**  

- [Gamerule](ScopeGameType)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SobGroup\_CanDoAbility](FunctionSobGroup_CanDoAbility)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
