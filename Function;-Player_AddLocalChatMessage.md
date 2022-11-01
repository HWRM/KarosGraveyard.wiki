### `Player_AddLocalChatMessage(<template_string>, <w_string>)`

#### Description

Adds a local chat message for the current player. The first parameter should be a string template to be filled in (according to [`printf`](https://cplusplus.com/reference/cstdio/printf/) rules), and the second parameter is a [wide-char](https://stackoverflow.com/questions/11287213/what-is-a-wide-character-string-in-c-language) (as [userdata](https://www.lua.org/manual/4.0/manual.html#userdata).

In stock files, the first parameter is usually an index to a line contained in a `.dat` file, which are done in the form `"$<index>"`, i.e `$1234` would load the line labelled `1234` somewhere in a `.dat` file.

#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `template_string`   | `string` | A string template which follows [`printf`](https://cplusplus.com/reference/cstdio/printf/) formatting rules. In stock files, this is normally an index to a template string in a `.dat` file, such as `"$1231"` (found in `engine.dat`). |
| `w_string`  | [`userdata`](https://www.lua.org/manual/4.0/manual.html#userdata) | A userdata value containing a [wide-char](https://stackoverflow.com/questions/11287213/what-is-a-wide-character-string-in-c-language) string.  |

#### Example

This example comes from `leveldata/multiplayer/lib/main.lua`

```lua
local playerIndex = 0;
local playerCount = Universe_PlayerCount();

-- loop through all players...
while (playerIndex < playerCount) do
	-- if this player is alive but has no build-capable ships...
	if (Player_IsAlive(playerIndex) == 1 and Player_HasShipWithBuildQueue(playerIndex) == 0) then
		-- kill them
		Player_Kill(playerIndex);
		-- if this script is running on a machine which is not the player we just killed...
		if playerIndex ~= Universe_CurrentPlayer() then
			-- get the player's name
			local playerNameW = Player_GetName(playerIndex);
			-- play a sound effect
			Sound_SpeechPlay("data:sound\\speech\\missions\\m_15\\47100");
			-- print a chat message for this player
			-- the string "$1231" refers to a line in `engine.dat`, and part of this line will be
			-- replaced by the value of playerNameW 
			Player_AddLocalChatMessage("$1231", playerNameW);
		end
	end
	playerIndex = playerIndex + 1;
end
```

We send a chat message to every player who is not the dying player, the contents of this message are pulled from `engine.dat` and filled in with the player's name.


#### Related Pages

- [`Player_GetName`](Function;-Player_GetName)
- [`Message_FormatF<arg_types>`](`Function;-Message_FormatF`)
- [`Subtitle_Message_Handlerw`](Function;-Subtitle_Message_Handlerw)
- [Function Reference](Function-Reference)