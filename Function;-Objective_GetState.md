### **Objective_GetState(\<objective_ID\>)**
  
#### Description

Returns the current [`ObjectiveState`](Variable;-ObjectiveState) of the given [objective](Dictionary;-Objective).

Update this value with the corresponding [`Objective_SetState`](Function;-Objective_SetState).

#### Example

```lua
local kill_cruiser_objective = Objective_Add("kill-battlecruiser", OT_Primary); -- `kill_cruiser_objective` will be an integer (the objective's ID)

print(Objective_GetState(kill_cruiser_objective)); -- prints `1`, which corresponds to the `OS_Incomplete` variable's value
Objective_SetState(kill_cruiser_objective, OS_Complete);
print(Objective_GetState(kill_cruiser_objective)); -- prints `2`, which corresponds to the `OS_Complete` variable's value
```

#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `objective_ID`  | `number` | The integer ID of the object to get the state of. |
| `new_state`     | [`ObjectiveState`](Variable;-Objective)(`number`) | The [state](Variable;-ObjectiveState) of the objective. |

#### Related Pages

- [Dictionary: Objective](Dictionary;-Objective)
- [`Objective_Add`](Function;-Objective_Add)
- [`Objective_SetState`](Function;-Objective_SetState)