**Homeworld Remastered Karos Graveyard** : [FunctionSobGroup\_AreAnyFromTheseAttackFamilies](FunctionSobGroup_AreAnyFromTheseAttackFamilies)

**SobGroup\_AreAnyFromTheseAttackFamilies(\<sSobGroupName\>, \<sFamilies\>)**  
  
**Description**  

Returns true if any ship in \<sSobGroupName\> belongs to any of the specified attack families.

  
**Example**  

`if SobGroup_AreAnyFromTheseAttackFamilies("Player_Ships1", "Fighter, Corvette, Frigate, Capturer, SmallCapitalShip")==0 then` ... code ... `end`

  
**Arguments**  

**\<sSobGroupName\>:** the name of the sobgroup.  
**\<sFamilies\>**: a comma separated string (e.g., "Frigate, Corvette, Fighter"), where each entry is an attack family name from "...\\data\\scripts\\FamilyList.lua".

  
  
**Related Pages:**  

[Function Reference](FunctionReference)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
