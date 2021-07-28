**SobGroup_GetActualSpeed(\<sGroupName\>)**  
  
#### Description

Returns the '_actual_', current average speed of the ships in `sGroupName`, **squared**.

To get a more intuitive value, take the [`sqrt`](Function;-sqrt) of this function's return.

**Note:** Many things can effect a ship's speed, including its stance and formation. You can see that all homeworld 2 strikecraft are _slightly_ slower than advertised since they travel in formations (which slow them down a little).
  
#### Example

```lua
-- `"my-kus-interceptor"` being a single kushan interceptor travelling at max speed:
local speed_sq = SobGroup_GetActualSpeed("my-kus-interceptor"); -- returns ~237169
print(sqrt(speed_sq)); -- returns 487, which is the max speed as defined in `kus_interceptor.ship`
```
  
#### Arguments

| **Param**     | **Type** | **Description**                                                    |
|---------------|----------|--------------------------------------------------------------------|
| `sGroupName`  | `string` | The sobgroup who's instantaneous speed (squared) will be returned. |

  
#### Scope

[Ship](Scope;-Ship)  

#### Related Pages

- [Function Reference](Function-Reference)
- [`SobGroup_GetSpeed`](Function;-GetSpeed)
- [`SobGroup_SetSpeed`](Function;-SetSpeed)
- [`SobGroup_SetMaxSpeed`](Function;-SetMaxSpeed)
- [`SobGroup_SetMaxSpeedMultiplier`](Function;-SetMaxSpeedMultiplier)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
