**SobGroup_SetROE(\<target_group\>, \<[new_ROE](Variable;-ROE)\>)**  
  
#### Description

Sets the ROE ('Rules Of Engagement', referred to ingame as 'tactics') for a group.

#### Example

```lua
-- Sets all ships in CustomGroup to passive ROE
SobGroup_SetROE(CustomGroup, PassiveROE);
```
#### Arguments


| **Param**       | **Type** | **Description**                                                                      |
|-----------------|----------|--------------------------------------------------------------------------------------|
| `target_group` | `string` | The name of the group who's ROE will be modified.                                     |
| `new_ROE`   | [`ROE (integer)`](Variable;-ROE) | `0` to `2`, or better use the [global variables](Variable;-ROE). |

#### Scope

- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages

- [ROE](Variable;-ROE)