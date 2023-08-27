### **SobGroup_MakeDead([\<group\>](Dictionary;-SobGroup))**

#### Description

Makes the ships in `group` dead. They die.

#### Arguments

| **Param**       | **Type** | **Description**                        |
|-----------------|----------|----------------------------------------|
| `group`         | `string` | A [SobGroup](Dictionary;-SobGroup), who's ships will die.      |

#### Example

```lua
local player_1_ships = SobGroup_Fresh();
SobGroup_SobGroupAdd(player_1_ships, "Player_Ships1");

-- die
SobGroup_MakeDead(player_1_ships);
```

> See: [`Player_Ships`](Dictionary;-Player_Ships)