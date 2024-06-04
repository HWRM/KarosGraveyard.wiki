**SobGroup_Disable(\<sSobGroup\>, \<iDisabled\>)**  
  
#### Description

Causes `sSobGroup` to become 'stunned' (as if they'd been hit by a sufficiently strong EMP). **Where iDisabled is the amount of seconds a sobgroup should be disabled, to undo the effect earlier call this function again on the same ships and pass `0` for `iDisabled`!**

Stunned ships can receive attack, move, dock, and many other orders. However, they are unable to perform most actions while 'stunned', and will instead remain motionless.

Some actions _can_ still be performed, such as hyperspacing through a gate. // Since this function was not documented properly, this could be wrong and requires further testing.

#### Example

```lua
-- stuns the group (for 60 seconds)
SobGroup_Disable("my-group", 60);

-- unstuns the group
SobGroup_Disable("my-group", 0);
```

#### Arguments

| **Param**   | **Type**       | **Description**                               |
|-------------|----------------|-----------------------------------------------|
| `sSobGroup` | `string`       | The target SobGroup.                          |
| `iDisabled` | `number (int)` | The amount of seconds the group should be stunned |

#### Returns

_`nil`_

#### Scope
  
#### Related Pages

- [Function Reference](Function-Reference)

## Comments

New HWRM fn.