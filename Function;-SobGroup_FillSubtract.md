### **SobGroup_FillSubtract(\<output_group\>, \<source_group\>, \<subtract_group\>)**  
  
#### Description

Only usable in campaign scripts.

There is also [`SobGroup_FillSubstract`](Function;-SobGroup_FillSubstract), which is useable in more scopes, such as custom code.

Fills `output_group` with the remainder obtained after subtracting all members of `subtract_group` from `source_group` (e.g., if `source_group` contains A, B, and C, and `subtract_group` contains B, then `output_group` will contain only A and C).

#### Example

```lua
-- fills `"my_group"` with all the ships in `"Player_Ships0"` sans those in `"my-other-group"`
SobGroup_FillSubtract("my_group", "Player_Ships0", "my-other-group")
```

#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `output_group`  | `string` | A [SobGroup](Dictionary;-SobGroup). The group will contain ships from `source_group` sans those found in `subtract_group`. |
| `source_group`     | `string` | A [SobGroup](Dictionary;-SobGroup). |
| `subtract_group` | `string` | A [SobGroup](Dictionary;-SobGroup). |


#### Related Pages

- [`SobGroup_FillSubstract`](Function;-SobGroup_FillSubstract)

