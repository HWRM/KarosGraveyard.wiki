### **Objective_Add(\<objective_name\>, [\<objective_type\>](Variable;-ObjectiveType))**
  
#### Description

Adds a new [objective](Dictionary;-Objective). Returns the ID of the newly created objective.

There is an associated [`Objective_Add`](Function;-Objective_Add) for naming an objective with a normal Lua string.

💡 Objectives begin in the `OS_Incomplete` [`ObjectiveState`](Variable;-ObjectiveState), which displays them immediately in the 'OBJECTIVES' pane. To hide an objective, set its state to `OS_Off` using [`Objective_SetState`](Function;-Objective_SetState).

#### Example

```
-- `kill_bc_wstr` is some wide-char string from an API call
local kill_cruiser_objective = Objective_Addw(kill_bc_wstr, OT_Primary); -- `kill_cruiser_objective` will be an integer (the objective's ID)

-- later, after the player blows up that battlecruiser:
Objective_SetState(kill_cruiser_objective, OS_Complete);
```
  
#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `objective_name` | [`userdata`](https://www.lua.org/manual/4.0/manual.html#userdata) | A userdata value containing a [wide-char](https://stackoverflow.com/questions/11287213/what-is-a-wide-character-string-in-c-language) string.  |
| `objective_type` | [`ObjectiveType`](Variable;-Objective)(`number`) | The [type](Variable;-Objective) of the objective. |
  
#### Related Pages

- [Dictionary: Objective](Dictionary;-Objective)
- [`Objective_Add`](Function;-Objective_Add)
- [`Objective_AddPresetID`](Function;-Objective_AddPresetID)
- [`Objective_SetState`](Function;-Objective_SetState)
