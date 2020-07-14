**setTacticsMults(\<rShipTable\>, \<sModifier\>, \<fAggressive\>, \<fEvasive\> \<fNeutral\>)**

#### Description
Modifies stated value according to Aggressive, Evasive, or Neutral stance.

#### Example
```lua
setTacticsMults(NewShipType, "MAXSPEED", 1.0, 1.10, 1.0)
setTacticsMults(NewShipType, "ENGINEACCEL", 1.0, 0.80, 1.0)
setTacticsMults(NewShipType, "ENGINEBRAKE", 1.0, 1.0, 1.0)
setTacticsMults(NewShipType, "THRUSTER", 1.0, 1.0, 1.0)
setTacticsMults(NewShipType, "THRUSTERACCEL", 1.0, 0.80, 1.0)
setTacticsMults(NewShipType, "THRUSTERBRAKE", 1.0, 1.0, 1.0)
setTacticsMults(NewShipType, "ROTATION", 1.0, 1.10, 1.0)
setTacticsMults(NewShipType, "ROTATIONACCEL", 1.0, 1.10, 1.0)
setTacticsMults(NewShipType, "ROTATIONBRAKE", 1.0, 1.0, 1.0)
setTacticsMults(NewShipType, "WEAPONACCURACY", 1.0, 1.0, 1.0)
setTacticsMults(NewShipType, "WEAPONDAMAGE", 1.20, 1.0, 1.0)
setTacticsMults(NewShipType, "BULLETSPEED", 1.15, 1.0, 1.0)
setTacticsMults(NewShipType, "DAMAGEAPPLIED", 1.10, 0.90, 1.0)
setTacticsMults(NewShipType, "FIRERATE", 1.0, 1.25, 1.0)
setTacticsMults(NewShipType, "EXPIRETIME", 1.0, 0.75, 1.0)
```

#### Arguments
- **\<rShipTable\>**: Reference to the ship; this should be `NewShipType`.  
- **\<sModifier\>**: Type of modifier.
- **\<fAggressive\>**: Multiplier in Aggressive stance.
- **\<fEvasive\>**: Multiplier in Evasive stance.
- **\<fNeutral\>**: Multiplier in Neutral stance.

#### Scope
- [Object](Scope;-Object)

#### Related Pages
- [Function Reference](Function-Reference)

## Comments
- A missile will inherit a ships current stance at the time the missile is launched.

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Initial  