**HW2_Wait(\<fTime\>)**  
  
#### Description

This function must be called from within an event table. It specifies the time after which the next item in the event table will be executed.  
Note: this function is defined in "data\scripts\scar\scar_util.lua".  
Note: use [Wait_Start](Function;-Wait_Start) and [Wait_End](Function;-Wait_End) or [Universe_GameTime](Function;-Universe_GameTime) or [Rule_AddInterval](Function;-Rule_AddInterval) to set up timed events outside event tables.

  
#### Example

`HW2_Wait(5)`

  
#### Arguments

\<fTime\>: the length of time (in seconds) before the next item in the event table is executed.

  
#### Scope

- [Gamerule](Scope;-GameType)

  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
