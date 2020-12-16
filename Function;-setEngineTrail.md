**setEngineTrail(\<rNewObjectType\>, \<iIndex\>, \<fTrailLingerTime\>, \<sTrailTextureName\>, \<fBulgeFrequency\>, \<fTextureScrollFactor\>, \<fTextureScaleactor\>, \<fDiameterFactor\>)**  
  
#### Description
Parameters for engine trails that follow behind each ship when in motion. Corresponding DAE/HOD joint must start at index EngineNozzle1 instead of EngineNozzle0.
  
#### Example
```lua
setEngineTrail(NewShipType, 0, 4, "trail_ribbon.tga", 1, 2, 0.025, 3)`
```
  
#### Arguments
- **\<rNewObjectType\>**: [NewShipType](Dictionary;-NewShipType) or [NewMissileType](NewMissileType).  
- **\<iIndex\>**:  
- **\<fTrailLingerTime\>**:  
- **\<sTrailTextureName\>**:  
- **\<fBulgeFrequency\>**:  
- **\<fTextureScrollFactor\>**:  
- **\<fTextureScaleactor\>**:  
**\<fDiameterFactor\>**: thickness.

#### Scope
- [Missile](Scope;-Missile)
- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages
- [Function Reference](Function-Reference)

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes  