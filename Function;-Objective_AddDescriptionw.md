### **Objective_AddDescriptionw(\<objective_ID\>, \<description\>)**
  
#### Description

Adds a new line followed by the given description text to the current description of the given [`objective`](Dictionary;-Objective).

- To clear the old description and set it fresh, use [`Objective_SetDescriptionw`](Function;-Objective_SetDescriptionw) (or [`Objective_SetDescription`](Function;-Objective_SetDescription))
- There is an associated [`Objective_AddDescription`](Function;-Objective_AddDescription) for adding a description to an objective which is normal Lua string.

⚠️ It is currently untested whether or not you may mix normal and wide char strings in the description text block.

#### Example

```lua
local kill_cruiser_objective = Objective_Add("kill-battlecruiser", OT_Primary); -- `kill_cruiser_objective` will be an integer (the objective's ID)

-- `wstr_description` is some wide character string, presumably from an API call
Objective_AddDescriptionw(kill_cruisers_objective, wstr_description);
```
  
#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `objective_ID` | `number` | The integer ID of the object to add description text to. |
| `description` | [`userdata`](https://www.lua.org/manual/4.0/manual.html#userdata) | A userdata value containing a [wide-char](https://stackoverflow.com/questions/11287213/what-is-a-wide-character-string-in-c-language) string, containing text to add to the existing description of the objective. |

#### Related Pages

- [Dictionary: Objective](Dictionary;-Objective)
- [`Objective_AddDescription`](Function;-Objective_AddDescription)
- [`Objective_SetDescription`](Function;-Objective_SetDescription)
- [`Objective_SetDescriptionw`](Function;-Objective_SetDescriptionw)