**Homeworld Remastered Karos Graveyard** : [FunctionHW2\_CreateEventPointerSubSystem](FunctionHW2_CreateEventPointerSubSystem)

**HW2\_CreateEventPointerSobGroup(\<sSubSystemType\>, \<sSobGroupName\>)**  
  
**Description:**  

Creates an event pointer to the specified subsystem on the lead ship of the specified sobgroup and returns a pointer index.  
Note: this function is defined in "data\\scripts\\scar\\scar\_util.lua". It is the same function as [AddSubSystemFromSobGroup](FunctionEventPointer_AddSubSystemFromSobGroup) with a predefined white colour.

  
**Example**  

`g_pointer_default = HW2_CreateEventPointerSubSystem( "FighterProduction", "Mothership" )`

  
**Arguments:**  

**\<sSubSystemType\>**: the type of the subsystem to point to (as defined with NewSubSystemType.typeString within the subsystem files)  
**\<sSobGroupName\>**: the name of the sobgroup containing the subsystem

  
**Related Pages**:  

[Function Reference](FunctionReference)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
