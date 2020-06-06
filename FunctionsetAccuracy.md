**Homeworld Remastered Karos Graveyard** : [FunctionsetAccuracy](FunctionsetAccuracy)

**setAccuracy(\<vObjectType\>, \<bEnable\>, {\<vFamilyName1\> = \<fValue1\>,}, {\<vFamilyName2\> = \<fValue2\>,}, ... , {\<vFamilyNameN\> = \<fValueN\>,},)**  
  
**Description**  
  
  
**Example** *(from "hgn\_pulsar.wepn")*  

`setAccuracy(NewWeaponType, 1, {Fighter = 0.25,}, {Corvette = 0.4,}, {munition = 0.2,}, {Frigate = 0.6, damage = 1,}, {SmallCapitalShip = 0.6, damage = 1,}, {BigCapitalShip = 0.6, damage = 1,}, {ResourceLarge = 0.6, damage = 1,})`

  
**Arguments**  

**\<vObjectType\>**: should always be `NewWeaponType`.  
**\<bEnable\>**: enables/disables the ability. 0 means that the ability is added by something else, while 1 means that the ship has that ability from the beginning.  
**\<vFamilyName1\>** to **\<vFamilyNameN\>**: the name of a family.  
**\<fValue1\>** to **\<fValueN\>**: the accuracy multiplier versus the named family. Must be between 0 and 1.

  
**Scope:**  

- [Object Scope](ScopeObject)

  
**Related Pages:**  

[Function Reference](FunctionReference)

# Comments

Does it matter how many families are passed to the function as arguments?

\-- [MiKail](MiKail) (2005-07-10 23:24:44)

Isn't \<bEnable\> actually the default accuracy setting for all Families? The vFamilyName & fValue are then used to override the default setting.

\-- [GreyGhost](GreyGhost) (2006-12-06 05:11:50)

quite right,\<bEnable\> actually the default accuracy setting for all Families

\-- [TryanZhu](TryanZhu) (2007-08-23 02:06:05)

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
