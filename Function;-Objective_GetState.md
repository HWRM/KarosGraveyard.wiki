### **Objective_GetState(\<objective_ID\>)**
  
#### Description

Returns the current [`ObjectiveState`](Variable;-ObjectiveState) of the given [objective](Dictionary;-Objective).

#### Example

```lua
local kill_cruiser_objective = Objective_Add("kill-battlecruiser", OT_Primary); -- `kill_cruiser_objective` will be an integer (the objective's ID)

-- later, after the player blows up that battlecruiser:
Objective_SetState(kill_cruiser_objective, OS_Complete);
```

#### Arguments

**\<iObjectiveIndex\>**: the index number of the objective (returned by [Objective_Add](Function;-Objective_Add)).

  
#### Scope

- [Gamerule](Scope;-GameType)

  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
