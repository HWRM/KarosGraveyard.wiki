**Homeworld Remastered Karos Graveyard** : [FunctionHW2_Wait](FunctionHW2_Wait)

**HW2_Wait(\<fTime\>)**  
  
**Description**:  

This function must be called from within an event table. It specifies the time after which the next item in the event table will be executed.  
Note: this function is defined in "data\\scripts\\scar\\scar_util.lua".  
Note: use [Wait_Start](FunctionWait_Start) and [Wait_End](FunctionWait_End) or [Universe_GameTime](FunctionUniverse_GameTime) or [Rule_AddInterval](FunctionRule_AddInterval) to set up timed events outside event tables.

  
**Example**:  

`HW2_Wait(5)`

  
**Argument**:  

\<fTime\>: the length of time (in seconds) before the next item in the event table is executed.

  
**Scope**:  

- [Gamerule](ScopeGameType)

  
**Related Pages**:  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
