**Homeworld Remastered Karos Graveyard** : [FunctionSobGroup\_SwitchOwner](FunctionSobGroup_SwitchOwner)

**SobGroup\_SwitchOwner(\<sSobGroupName\>, \<iPlayerIndex\>)**  
  
**Description**  

Switches ownership of \<sSobGroupName\> to \<iPlayerIndex\>.  
Note: The ships in \<sSobGroupName\> are removed from \<sSobGroupName\> unless this effect is disabled with [SobGroup\_SetSwitchOwnerFlag](FunctionSobGroup_SetSwitchOwnerFlag).

  
**Example**  

`SobGroup_SwitchOwner( "Dreadnaught", 3)`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<iPlayerIndex\>**: a player index number.

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

The note above does not use a complete senetence. What are you trying to say?

\-- [MiKail](MiKail) (2007-01-10 01:38:12)

looks to me that the sobgroup is emptied after ownership changes unless you use that other function

\-- [GreyGhost](GreyGhost) (2007-08-21 00:47:02)

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
