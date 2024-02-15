### **Objective_SetDescriptionw(\<objective_ID\>, \<description\>)**
  
#### Description

Clears and then sets the description of the given [`objective`](Dictionary;-Objective) to some 'wide character' string value (in Lua, a [`userdata`](https://www.lua.org/manual/4.0/manual.html#userdata) type).

- To append to the existing description instead, use [`Objective_AddDescriptionw`](Function;-Objective_AddDescriptionw) (or [`Objective_AddDescription`](Function;-Objective_AddDescription))
- There is an associated [`Objective_SetDescription`](Function;-Objective_SetDescription) for setting a description to an objective which is a normal Lua string.

#### Example

```lua
local kill_cruiser_objective = Objective_Add("kill-battlecruiser", OT_Primary); -- `kill_cruiser_objective` will be an integer (the objective's ID)

-- `wstr_description` is some wchar string, presumably from an API call
Objective_SetDescriptionw(kill_cruiser_objective, wstr_description);
```

#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `objective_ID`  | `number` | The integer ID of the object to add description text to. |
| `description`   | [`userdata`](https://www.lua.org/manual/4.0/manual.html#userdata) | A userdata value containing a [wide-char](https://stackoverflow.com/questions/11287213/what-is-a-wide-character-string-in-c-language) string, containing text to set as the description of the objective. |

#### Related Pages

- [Dictionary: Objective](Dictionary;-Objective)
- [`Objective_Add`](Function;-Objective_Add)
- [`Objective_SetDescription`](Function;-Objective_SetDescription)
- [`Objective_AddDescription`](Function;-Objective_AddDescription)
- [`Objective_AddDescriptionw`](Function;-Objective_AddDescriptionw)