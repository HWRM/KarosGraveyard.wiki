**Homeworld Remastered Karos Graveyard** : [FunctionEventPointer\_AddSobGroup](FunctionEventPointer_AddSobGroup)

**EventPointer\_AddSobGroup(\<sSobGroupName\>, \<iColour\>, \<fRadius\>)**  
  
**Description**  

Displays an event pointer around the lead ship of \<sSobGroupName\> and returns a pointer index.

  
**Example** *(from SCAR\_Util.lua)*  

`pointerID = EventPointer_AddSobGroup(group, HW2_rgb(230, 230, 230), 0)`

  
**Arguments**  

**\<sSobGroupName\>**: the sobgroup to add the event pointer around.  
**\<iColour\>**: an integer representation of an RGB color code. Note: use the [HW2\_rgb](FunctionHW2_rgb) function to convert standard RGB color values (ranging from 0 to 255) to the required integer.  
**\<fRadius\>**: in meters. If set to 0, the bounding radius will be used, instead.

  
**Related Pages:**  

[Function Reference](FunctionReference)

[HW2\_rgb](FunctionHW2_rgb)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
