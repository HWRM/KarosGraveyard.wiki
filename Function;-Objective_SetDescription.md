### **Objective_SetDescription(\<objective_ID\>, \<description\>)**
  
#### Description

Clears and then sets the description of the given [`objective`](Dictionary;-Objective).

- To append to the existing description instead, use [`Objective_AddDescription`](Function;-Objective_AddDescription) (or [`Objective_AddDescriptionw`](Function;-Objective_AddDescriptionw))
- There is an associated [`Objective_SetDescriptionw`](Function;-Objective_SetDescriptionw) for setting a description to an objective which is a 'wide string'.

#### Example

```lua
local kill_cruiser_objective = Objective_Add("kill-battlecruiser", OT_Primary); -- `my_objective` will be an integer (the objective's ID)

Objective_SetDescription(kill_cruiser_objective, "Eliminate the enemy Battlecruisers in the area.");
```

The final description would be

```
Eliminate the enemy Battlecruisers in the area.

Additional enemy re-enforcements have arrived; proceed with caution.
```
  
#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `objective_ID` | `number` | The integer ID of the object to add description text to. |
| `description` | `string` | Text to set as the description of the objective. |

#### Related Pages

- [Dictionary: Objective](Dictionary;-Objective)
- [`Objective_Add`](Function;-Objective_Add)
- [`Objective_SetDescriptionw`](Function;-Objective_SetDescriptionw)
- [`Objective_AddDescription`](Function;-Objective_AddDescription)
- [`Objective_AddDescriptionw`](Function;-Objective_AddDescriptionw)