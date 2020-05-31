**Homeworld Remastered Karos Graveyard** : [FunctionPing\_AddDescription](FunctionPing_AddDescription)

**Ping\_AddDescription(\<iPingIndex\>, \<iLineNum\>, \<sDescription\>)**  
  
**Description**  

Adds a description to a ping.

  
**Example**  

`Ping_AddDescription(ping_resource_operation_id, 0, "$40900")`

  
**Arguments**  

**\<iPingIndex\>:** the index number of the ping.  
**\<iLineNum\>:** the line number of the description. Note: the target drones in M01 are an example of a multiple-line ping description.  
**\<sDescription\>**: the text description of the ping. Can be a raw string or a localization ID.

  
**Scope**  

- [Gamerule](ScopeGameType)

  
**Related Pages:**  

[Gamerule](ScopeGameType)

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

iLineNum does mean "the line number of the description to add" :D  
line 0 is the upper line, line 1 the second one, and so on - the target drones in M01 are an example of multiple line ping description

\-- [SunTzu](SunTzu) (2005-11-22 16:44:27)

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
