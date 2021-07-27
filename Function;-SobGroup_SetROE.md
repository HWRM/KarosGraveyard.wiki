**SobGroup_SetROE(\<sSobGroupName\>, \<[iROE](Variable;-ROE)\>)**  
  
#### Description
- Set ROE (Rules Of Engagement, referred to ingame as 'tactics') for a group.

#### Example
```lua
-- Sets all ships in CustomGroup to passive ROE
SobGroup_SetROE(CustomGroup, PassiveROE);
```
#### Arguments


| **Param**       | **Type** | **Description**                                                                      |
|-----------------|----------|--------------------------------------------------------------------------------------|
| `sSobGroupName` | `string` | The group who's ROE will be modified                                             |
| `iROE`   | [`ROE (integer)`](Variable;-ROE) | `0` to `2`, or better use the [global variables](Variable;-ROE). |

#### Scope

- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages

- [Function Reference](Function-Reference)
- [ROE](Variable;-ROE)

## Comments