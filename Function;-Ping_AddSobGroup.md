### **Ping_AddSobGroup(\<ping_label\>, [\<ping_type\>](Alias;-PingType), \<sobgroup\>)**

#### Description

Adds a new 'ping' of the specified `ping_type` to the specified `sobgroup`. The ping location will be centered on the first ship in the group. On hover, the `ping_label` is displayed next to the ping's circle.
  
#### Example

```lua
-- Creates a new ping at the position of the first ship in the group 'Player_Ships0' with the type 'anomaly':
Ping_AddSobGroup("Hello World!", "anomaly", "Player_Ships0");
```

#### Arguments

| **Param**     | **Type** | **Description**                                |
|---------------|----------|------------------------------------------------|
| `ping_label`  | `string` | Label text to be shown next to the ping's circle when hovered by the mouse. |
| `ping_type`   | [`PingType`](Alias;-PingType) (`string`) | The ping type. See [`PingType`](Alias;-PingType). |
| `sobgroup`    | `string` | The name of a [sobgroup](Dictionary;-SobGroup). If the group is empty, the ping is not displayed. |

#### Related Pages

- [`Ping_AddPoint`](Function;-Ping_AddPoint)
- [`Ping_AddVector`](Function;-Ping_AddVector)
