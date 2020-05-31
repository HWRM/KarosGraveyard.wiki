**Homeworld Remastered Karos Graveyard** : [FunctionaddSalvage](FunctionaddSalvage)

**addSalvage(\<sChunkType\>, \<tPosition\>, \<fRU\>, ?, ?, ?, ?)**  
  
**Description**  

Adds a piece of salvageable debris to a ".level" file.

  
**Example**  

`addSalvage("Slv_Chunk_Lrg03", {0.0, 0.0, 0.0,}, 100, 0, 0, 0, 0)`

  
**Arguments**  

**\<sChunkType\>**: the type of debris. Ranges from Slv\_Chunk\_Lrg01 to Slv\_Chunk\_Lrg05, with 1 being the smallest and 5 being the largest. You can also put in Slv\_Chunk\_Sml01 through to 08.  
**\<tPosition\>**: a table containing the X, Z, and Y coordinates.  
**\<fRU\>**: a multiplier applied to the default RU amount contained in each debris type.  
**?**: dunno.  
**?**: dunno.  
**?**: dunno.  
**?**: dunno.

  
**Scope**  

- [Level](ScopeLevel)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[Malignus's Mapping Tutorial](MappingTutorial)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
