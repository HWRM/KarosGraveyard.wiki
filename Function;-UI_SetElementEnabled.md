### `UI_SetElementEnabled(stylesheet_name, element_name, enabled)`
  
#### Description

Enables or disables the named UI element belonging to the named stylesheet.

The named sheet should be defined in ui/newui/ (see newmainmenu as an example).

#### Example

```lua
-- 'MyCoolSheet' is a UI stylesheet defined somewhere in `ui/newui`,
-- 'NeatButton' is an element defined in that sheet
UI_SetElementEnabled("MyCoolSheet", "NeatButton", 1);
```
  
#### Arguments

| **Param**      | **Type**       | **Description**                                                                    |
|----------------|----------------|------------------------------------------------------------------------------------|
| `stylesheet_name` | `string`       | A stylesheet (somewhere in `ui/newui`).        |
| `element_name` | `string` | A UI element defined in the given stylesheet. |
| `enabled`      | `number` | Either `0` or `1`          |

#### Returns

_`nil`_
  
#### Related Pages

- [Function Reference](Function-Reference)
- [UI_SetElementVisible](Function;-UI_SetElementVisible)
