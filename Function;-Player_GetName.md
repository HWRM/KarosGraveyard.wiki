### `Player_GetName(<player_index>)`
  
#### Description

Returns a [userdata](https://www.lua.org/manual/4.0/manual.html#userdata) type, which is presumably a [`wchar_t*`](https://stackoverflow.com/questions/11287213/what-is-a-wide-character-string-in-c-language) string.

Wide char userdata is only usable with certain other stock functions:

- [`Subtitle_Messagew`](Function;-Subtitle_Messagew)
- [`Message_FormatF<arg_types>`](Function;-Message_Format)

It appears that there is no way to convert this data into a normal Lua string.

#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `player_index`  | `number` | The index of the player who's wchar name we want. Player 0 is always the 'human' player, or the host in the case of a multiplayer game. |

  
#### Example
```lua
local player_name_wchar = Player_GetName(0);
Subtitle_Messagew(player_name_wchar, 5);
```

#### Related Pages

- [`Subtitle_Messagew`](Function;-Subtitle_Messagew)
- [`Message_FormatF<arg_types>`](Function;-Message_Format)
- [Function Reference](Function-Reference)