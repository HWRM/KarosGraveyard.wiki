**setMiscValues(\<tObjectType\>, \<fRecoilDistance\>, \<fSlaveFireDelay\>)**  
  
#### Description
Determines barrel recoil and slave firing delay for the associated weapon (this function is found in the \*.wepn file.)
  
#### Example
```lua
setMiscValues(NewWeaponType, 1, 2)
```

#### Arguments
- **\<vObjectType\>**: should always be `NewWeaponType`.
- **\<fRecoilDistance\>**: how far (in meters) the barrel recoils after firing.
- **\<fSlaveFireDelay\>**: delay (in seconds) between the weapon firing and the slave firing. Note: The total time it takes to fire the weapon and all of its slaves must be less than the weapon's firing time (see [StartWeaponConfig](Function;-StartWeaponConfig).)
    Note: the "SlaveFireDelay" means: for turret with 2 barrels(or missile/torpedo platform with 2~8 tubes),they can shot 2 bullet at the same time, but it looks not continuous, so there must be a "time interval" between each bullet, and that is "SlaveFireDelayTime".-SutchAwson
#### Scope  
- [Object](Scope;-Object)
- [Weapon](Scope;-Weapon)
  
#### Related Pages
- [Function Reference](Function-Reference)
- [StartWeaponConfig](Function;-StartWeaponConfig)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
