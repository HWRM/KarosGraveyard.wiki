### `SobGroup_Copy(target_group, original_group)`
  
#### Description

Fills `target_group` with all ships in `original_group` (copying it). Both groups must exist before being passed to this function.

Note that although this function is _similar_ to [`SobGroup_SobGroupAdd`](Function;-SobGroup_SobGroupAdd), `SobGroup_Copy` will _overwrite_ the contents of `target_group` instead of just adding to it.

These are therefore equivalent:

```lua
SobGroup_Clear("my-group");
SobGroup_SobGroupAdd("my-group", "source-group");
```
```lua
SobGroup_Copy("my-group", "source-group");
```

#### Example

```lua
-- Creates a new group referenced by the string "my-group-copy" containing anything that "my-original-group" contained.
SobGroup_Copy("my-group-copy", "my-original-group");
```
  
#### Arguments

| **Param**        | **Type** | **Description**                                    |
|------------------|----------|----------------------------------------------------|
| `target_group`   | `string` | The name of the new group which will be copied to. |
| `original_group` | `string` | The name of the original group to copy from.       |

#### Returns

_`nil`_

#### Related Pages

- [Function Reference](Function-Reference)
- [SCAR (SCripting at Relic) Reference](SCAR)
- [`SobGroup_Clone`](UserFunction;-SobGroup_Clone)
- [`SobGroup_SobGroupAdd`](Function;-SobGroup_SobGroupAdd)

## Comments

This is a new HWRM function, but it seems that it does the exact same thing as [`SobGroup_Create`](Function;-Sobgroup_Create).
