### `Subtitle_Messagew(<w_string>, <duration>)`
  
#### Description

Displays a message on the player's screen. In a singleplayer context this will always be the human player. In multiplayer, it appears that [`Universe_CurrentPlayer`](Function;-Universe_CurrentPlayer) is necessary to send messages to particular players.

Wide-char strings are not creatable by Lua - instead they come from the engine via a handlful of stock functions:

- [`Player_GetName`](Function;-Player_GetName)
- [`Message_FormatF<arg_types>`](`Function;-Message_FormatF`)

#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `w_string`  | [`userdata`](https://www.lua.org/manual/4.0/manual.html#userdata) | A userdata value containing a [wide-char](https://stackoverflow.com/questions/11287213/what-is-a-wide-character-string-in-c-language) string.  |
| `duration`  | `number` | The duration to display the message for, in seconds. |

  
#### Example
```lua
local player_name_wchar = Player_GetName(0);
Subtitle_Messagew(player_name_wchar, 5);
```

#### Related Pages

- [`Player_GetName`](Function;-Player_GetName)
- [`Message_FormatF<arg_types>`](`Function;-Message_FormatF`)
- [Function Reference](Function-Reference)