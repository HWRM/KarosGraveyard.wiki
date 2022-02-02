### `UI_SetElementVisible(screen_name, element_name, visible)`
  
#### Description

Shows or hides the named UI element belonging to the named screen.

The named screen should be defined somewhere and loaded in `ui/newui/uisettings.lua` (see newmainmenu as an example).

**Note:** A 'screen' is simply a collection of UI elements, not necessarily a screen-covering page as you might imagine.

#### Example

```lua
-- 'MyCoolSheet' is a UI screen defined somewhere in `ui/newui`,
-- 'NeatButton' is an element defined in that sheet
UI_SetElementVisible("MyCoolSheet", "NeatButton", 1);
```
  
#### Arguments

| **Param**      | **Type**       | **Description**                                                                    |
|----------------|----------------|------------------------------------------------------------------------------------|
| `screen_name` | `string`       | A screen.        |
| `element_name` | `string` | A UI element defined in the given screen. |
| `enabled`      | `number` | Either `0` or `1`          |

#### Returns

_`nil`_
  
#### Related Pages

- [Function Reference](Function-Reference)
- [UI_SetElementEnabled](Function;-UI_SetElementEnabled)
