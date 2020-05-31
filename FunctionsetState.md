**Homeworld Remastered Karos Graveyard** : [FunctionsetState](FunctionsetState)

**setState(\<sShipName\>, \<sStateName\>, \<bState\>)**  
  
**Description**  

Sets the specified state within the ship's MADState class. Will not trigger a call to the corresponding **\_OnSet** Lua function. This is useful for making the setting of a state dependent upon an animation completing, or reaching a pause point.  
Returns nothing.

  
**Example**  

`  `

  
**Arguments**  

**\<sShipName\>**: Sob\* Passed from game  
**\<sStateName\>**: string Name of state. See state name table above.  
**\<bState\>**: bool (0/1) Is state on or off

  
**Scope**  

- [Madstate](ScopeMadstate)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
