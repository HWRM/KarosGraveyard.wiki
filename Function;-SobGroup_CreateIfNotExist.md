### `SobGroup_CreateIfNotExist(group_name)` 
  
#### Description

Creates an new, empty SobGroup referenced by `group_name`, if it doesn't already exist.

This function is presumably identical to [`SobGroup_Create`](Function;-Sobgroup_Create).

#### Example

```lua
SobGroup_Create("my-group"); -- Creates a new group referenced by the string "my-group", if it doesn't already exist.
```
  
#### Arguments

| **Param**       | **Type** | **Description**                          |
|-----------------|----------|------------------------------------------|
| `group_name`    | `string` | The name of the (potentially new) group. |

#### Returns

_`nil`_

#### Related Pages

- [Function Reference](Function-Reference)
- [SCAR (SCripting at Relic) Reference](SCAR)
- [`SobGroup_Create`](Function;-SobGroup_Create)

## Comments

This is a new HWRM function, but it seems that it does the exact same thing as [`SobGroup_Create`](Function;-Sobgroup_Create).

## Page Status

Updated Formatting? Initial  
Updated for HWRM? Initial  
