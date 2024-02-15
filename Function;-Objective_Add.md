### **Objective_Add(\<objective_name\>, [\<objective_type\>](Variable;-ObjectiveType))**
  
#### Description

Adds a new [objective](Dictionary;-Objective). Returns the ID of the newly created objective.

- To create an object with a predefined ID, use [`Objective_AddPresetID`](Function;-Objective_AddPresetID).
- There is an associated [`Objective_Addw`](Function;-Objective_Addw) for naming an objective with a 'wide string'.

💡 Objectives begin in the `OS_Incomplete` [`ObjectiveState`](Variable;-ObjectiveState), which displays them immediately in the 'OBJECTIVES' pane. To hide an objective, set its state to `OS_Off` using [`Objective_SetState`](Function;-Objective_SetState).

#### Example

```lua
local kill_cruiser_objective = Objective_Add("kill-battlecruiser", OT_Primary); -- `kill_cruiser_objective` will be an integer (the objective's ID)

-- later, after the player blows up that battlecruiser:
Objective_SetState(kill_cruiser_objective, OS_Complete);
```
  
#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `objective_name` | `string` | The name of the new objective. |
| `objective_type` | [`ObjectiveType`](Variable;-ObjectiveType)(`number`) | The [type](Variable;-ObjectiveType) of the objective. |
  
#### Related Pages

- [Dictionary: Objective](Dictionary;-Objective)
- [`Objective_AddPresetID`](Function;-Objective_AddPresetID)
- [`Objective_Addw`](Function;-Objective_Addw)
- [`Objective_SetState`](Function;-Objective_SetState)
