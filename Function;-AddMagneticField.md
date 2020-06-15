**addMagneticField(\<rShipTable\>,\<sFieldType\>,\<iRadius\>,\<iMissileBlockPercent\>,\<sMissileBlockEffect>,\<iBulletBlockPercent\>,\<iBulletBlockPercent\>,\<sBulletBlockEffect\>,\<iInstantBlockPercent\>,<sInstantBlockEffect\>,\<sFieldEffect\>)**

#### Description
Adds a field of \<sFieldType\> to a ship.

#### Example
```lua
addMagneticField(NewShipType,"MagneticField",1000,99,"defenseField_generic",15,"defenseField_generic",99,"plasma_hit_spray_MagneticField","defensefield_sphere_spray_TFF");
```

#### Arguments
**\<rShipTable\>**: Reference to the ship; this should be `NewShipType`.  
**\<sFieldType\>**: The type of field; only `"MagneticField"` seems available.  
**\<iRadius\>**: Radius (in meters?) (from ship origin?) of field effect.  
**\<iMissileBlockPercent\>**: Percentage of missiles blocked by field effect.  
**\<sMissileBlockEffect\>**: Reference to FX played when missile is blocked.  
**\<iBulletBlockPercent\>**: Percentage of bullets blocked by field effect.  
**\<sBulletBlockEffect\>**: Reference to FX played when bullet is blocked.  
**\<iInstantBlockPercent\>**: Percentage of instant hit weapons blocked by field effect.  
**\<sInstantBlockEffect\>**: Reference to FX played when instant hit weapon is blocked.
**\<sFieldEffect\>**: Reference to FX played when MagneticField is active.

#### Scope
[Object](Scope;-Object)

#### Related Pages
- [Function Reference](Function-Reference)

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes