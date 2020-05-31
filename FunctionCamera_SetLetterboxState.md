**Homeworld Remastered Karos Graveyard** : [FunctionCamera\_SetLetterboxState](FunctionCamera_SetLetterboxState)

**Camera\_SetLetterboxState(\<bState\>, \<fNumSeconds\>)**  
  
**Description**  

Sets the letter box state. The UI, if active, stays there. Note: the only reason to use this rather than [Camera\_SetLetterboxStateNoUI](FunctionCamera_SetLetterboxStateNoUI) is to be able to display custom screens while the letterbox is on. In that case, elements of the UI like taskbars and RU counts must be disabled with [UI\_SetElementVisible](FunctionUI_SetElementVisible) and similar functions. --[SunTzu](SunTzu)

  
**Example**  

`Camera_SetLetterboxState(1, 2)`

  
**Arguments**  

**\<bState\>**: 0 = no letterbox; 1 = letterbox  
**\<fNumSeconds\>**: number of seconds for the letterbox to appear/disappear

  
**Scope**  

- [Event](ScopeEvent)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
