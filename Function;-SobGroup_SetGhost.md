### `SobGroup_SetGhost(target_group, enable)`
  
#### Description

Causes ships in `target_group` to become _'ghosted'_, which is pretty much akin to a 'no-clip' mode whereby the affected ships ignore collision with other objects.

#### Example

```lua
-- ships in "my-group" will ignore collision
SobGroup_SetGhost("my-group", 0);

-- ... and later, maybe we want to re-enable collision:
SobGroup_SetGhost("my-group", 1);
```
  
#### Arguments

| **Param**      | **Type**       | **Description**                                                                    |
|----------------|----------------|------------------------------------------------------------------------------------|
| `target_group` | `string`       | The group who's ships will have their 'ghosted' status enabled or disabled.        |
| `enabled`      | `number (int)` | Either `0` for no-ghost, or `1` to enable ghosting.                                |

#### Returns

_`nil`_
  
#### Related Pages

[Function Reference](Function-Reference)

## Comments


