### `UI_SetElementVisible(stylesheet_name, element_name, visible)`
  
#### Description

Shows or hides the named UI element belonging to the named stylesheet.

The named sheet should be defined in ui/newui/ (see newmainmenu as an example).

#### Example

```lua
-- 'MyCoolSheet' is a UI stylesheet defined somewhere in `ui/newui`,
-- 'NeatButton' is an element defined in that sheet
UI_SetElementVisible("MyCoolSheet", "NeatButton", 1);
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
- [UI_SetElementEnabled](Function;-UI_SetElementEnabled)
