**setTargetBox(\<rShipTable>, \<iIndex\>, \<fXmin\>, \<fYmin\>, \<fZmin\>, \<fXmax\>, \<fYmax\>, \<fZmax\>)**

#### Example
```lua
setTargetBox(NewShipType, 0, -0.4,-0.7,-0.7, 0.4,0.7,0.4)
```

#### Arguments
- **\<rShipTable>**: Reference to the ship; this should be `NewShipType`.  
- **\<iIndex\>**: Index of the TargetBox; starts at 0. Up to eight target boxes per ship.
- **\<fXmin\>**: 
- **\<fYmin\>**:
- **\<fZmin\>**:
- **\<fXmax\>**:
- **\<fYmax\>**:
- **\<fZmax\>**:

#### Notes
- Dimensions range from -1 to 1 proportional to the bounding box of the collision mesh.
- [setTargetBox could greatly benefit big ships with complex shapes](https://forums.gearboxsoftware.com/t/ship-file-news-settargetbox-could-greatly-benefit-big-ships-with-complex-shapes/3458870)

#### Scope
- [Object](Scope;-Object)
- [Ship](Scope;-Ship)
- [SubSystem](Scope;-SubSystem)

#### Related Pages
- [Function Reference](Function-Reference)

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes  