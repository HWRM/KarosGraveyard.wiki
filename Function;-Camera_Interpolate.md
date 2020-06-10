**Camera_Interpolate(\<sFromCameraPoint\>, \<sToCameraPoint\>, \<fTransitTime\>)**  
  
#### Description

Interpolates between a pair of camera points created a level file with [addCamera](Function;-addCamera).  
Use "here" for \<sFromCameraPoint\> in order to interpolate from the current camera position.

  
#### Example

`Camera_Interpolate( "here", "Camera_Dreadnaught", 2)`

  
#### Arguments

**\<sFromCameraPoint\>**: name of the first camera point (or "here" to start from the current position)  
**\<sToCameraPoint\>**: name of the second camera point  
**\<fTransitTime\>**: number of seconds for the camera movement

  
#### Scope

- [Event](Scope;-Event)

  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
