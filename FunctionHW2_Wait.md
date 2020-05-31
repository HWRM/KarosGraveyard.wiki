**Homeworld Remastered Karos Graveyard** : [FunctionHW2\_Wait](FunctionHW2_Wait)

**HW2\_Wait(\<fTime\>)**  
  
**Description**:  

This function must be called from within an event table. It specifies the time after which the next item in the event table will be executed.  
Note: this function is defined in "data\\scripts\\scar\\scar\_util.lua".  
Note: use [Wait\_Start](FunctionWait_Start) and [Wait\_End](FunctionWait_End) or [Universe\_GameTime](FunctionUniverse_GameTime) or [Rule\_AddInterval](FunctionRule_AddInterval) to set up timed events outside event tables.

  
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
