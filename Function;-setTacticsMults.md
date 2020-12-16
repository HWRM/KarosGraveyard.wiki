**setTacticsMults(\<rShipTable\>, \<sModifier\>, \<fAggressive\>, \<fEvasive\> \<fNeutral\>)**

#### Description
Modifies stated value according to Aggressive, Evasive, or Neutral stance.

#### Example
```lua
setTacticsMults(NewShipType, "MAXSPEED", 1.0, 1.10, 1.0)
```

#### Arguments
- **\<rShipTable\>**: Reference to the ship; this should be `NewShipType`.  
- **\<sModifier\>**: Type of modifier. Valid values are: `MAXSPEED`, `ENGINEACCEL`, `ENGINEBRAKE`, `THRUSTER`, `THRUSTERACCEL`, `THRUSTERBRAKE`, `ROTATION`, `ROTATIONACCEL`, `ROTATIONBRAKE`, `WEAPONACCURACY`, `WEAPONDAMAGE`, `BULLETSPEED`, `DAMAGEAPPLIED`, `FIRERATE`, and `EXPIRETIME`.
- **\<fAggressive\>**: Multiplier in Aggressive stance.
- **\<fEvasive\>**: Multiplier in Evasive stance.
- **\<fNeutral\>**: Multiplier in Neutral stance.

#### Notes
- A missile will inherit a ships current stance at the time the missile is launched.

#### Scope
- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages
- [Function Reference](Function-Reference)

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes