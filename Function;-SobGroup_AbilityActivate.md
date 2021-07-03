**SobGroup_AbilityActivate(\<sSobGroupName\>, [\<iAbilityIndex\>](https://github.com/HWRM/KarosGraveyard/wiki/Variable;-Abilities), \<bActivate\>)**  
  
#### Description

Enables/disables \<iAbility\> for all the ships in \<sSobGroupName\>.  
Note: only works if the ship has the ability.

  
#### Example

`SobGroup_AbilityActivate("Mothership", AB_Dock, 0)`

  
#### Arguments

**\<sSobGroupName\>:** the name of the [SobGroup](Dictionary;-SobGroup).  
**\<iAbilityIndex\>:** the index number of the ability. See [SobGroup_CanDoAbility](Function;-SobGroup_CanDoAbility) for a list of abilities  
**\<bActivate\>:** 0 is disable, 1 is enable.

  
#### Scope

- [Gamerule](Scope;-GameType)

  
#### Related Pages

[Ability Code List](Variable;-Abilities)

[Function Reference](Function-Reference)

[SobGroup_CanDoAbility](Function;-SobGroup_CanDoAbility)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
