**Homeworld Remastered Karos Graveyard** : [FunctionaddNebula](FunctionaddNebula)

**addNebula(\<sNebulaName\>, \<sNebulaType\>, \<tPosition\>, \<tColor\>, ?, \<fSize\>)**  
  
**Description**  

Adds a nebula to a ".level" file. These damage ships\!

  
**Example**  

`addNebula("MyNebula", "M11_Bentusi_Radiation", {0.0, 0.0, 0.0,}, {1, 1, 1, 1,}, 0.0, 0.0)`

  
**Arguments**  

**\<sNebulaName\>**: the name of the nebula.  
**\<sNebulaType\>**: the type of nebula. Can be any of the following:  

"M05\_DustCloud\_Nebula"  
"M05\_NebualDustCloud\_NoRes"  
"M05\_NebualDustCloud\_NoRes2"  
"M05\_NebualDustCloud\_NoRes3"  
"M07\_Foundry\_Radiation"  
"M08\_NoDamage\_Radiation"  
"M11\_Bentusi\_Debris"  
"M11\_Bentusi\_Radiation"  
"MP\_Bentusi\_Radiation"  
"Nebula01\_Cream"  
"Nebula01\_Teal"  
"Nebula\_0"  
"Nebula\_Hiding"  
"Radiation"  

**\<tPosition\>**: a table containing the nebula's X, Z, and Y coordinates.  
**\<tColor\>**: a table containing the nebula's red, green, and blue color values, as well as its opacity (alpha). Color values must be a between 0 and 255. Opacity (alpha) must be a value between 0 and 1.  
**?**: dunno.  
**\<fSize\>**: the size of the nebula.

  
**Notes**  

This function must be called from within the DetermChunk() function.

  
**Scope**  

- [Level](ScopeLevel)

  
**Related Pages:**  

[FunctionReference](FunctionReference)

[Malignus's Mapping Tutorial](MappingTutorial)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
