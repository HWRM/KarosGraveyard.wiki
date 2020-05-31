**Homeworld Remastered Karos Graveyard** : [FunctionCamera\_Interpolate](FunctionCamera_Interpolate)

**Camera\_Interpolate(\<sFromCameraPoint\>, \<sToCameraPoint\>, \<fTransitTime\>)**  
  
**Description**  

Interpolates between a pair of camera points created a level file with [addCamera](FunctionaddCamera).  
Use "here" for \<sFromCameraPoint\> in order to interpolate from the current camera position.

  
**Example**  

`Camera_Interpolate( "here", "Camera_Dreadnaught", 2)`

  
**Arguments**  

**\<sFromCameraPoint\>**: name of the first camera point (or "here" to start from the current position)  
**\<sToCameraPoint\>**: name of the second camera point  
**\<fTransitTime\>**: number of seconds for the camera movement

  
**Scope**  

- [Event](ScopeEvent)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
