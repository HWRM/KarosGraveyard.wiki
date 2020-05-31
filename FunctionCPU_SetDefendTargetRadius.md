**Homeworld Remastered Karos Graveyard** : [FunctionCPU\_SetDefendTargetRadius](FunctionCPU_SetDefendTargetRadius)

**CPU\_SetDefendTargetRadius(\<iPlayerIndex\>, \<iTargetIndex\>, \<fDistance\>)**  
  
**Description**  

Sets the distance within which to defend the target. In other words, the CPU will attack any enemy coming into the set range.

  
**Example**  

`CPU_SetDefendTargetRadius(1, DefendMakaanCPU1, 8000)`

  
**Arguments**  

**\<iPlayerIndex\>**: the index number of the CPU player.  
**\<iTargetIndex\>**: the index number of the target. This value is returned by [CPU\_AddDefendSobGroup()](FunctionCPU_AddDefendSobGroup) and other functions.  
**\<fDistance\>**: float, a distance radius.

  
**Related Pages:**  

[CPU\_AddDefendSobGroup()](FunctionCPU_AddDefendSobGroup)

[Function Reference](FunctionReference)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
