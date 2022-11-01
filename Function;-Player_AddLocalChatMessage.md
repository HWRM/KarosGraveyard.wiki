### `Player_AddLocalChatMessage(<template_string>, <replacement>)`

#### Description

Adds a local chat message for the current player. 

The first parameter should be a _template string_, which is a string with **one** replacement symbol. Replacements follow the same rules as ([`printf`](https://cplusplus.com/reference/cstdio/printf/), e.g: `"my wide char string is: %ls"`. The second parameter is a value to replace the replacement symbol (we would get `"my wide char string is: Fear"` with `Player_AddLocalChatMessage("my wide char string is: %ls", Player_GetName(0));` if a player called `"Fear"` was running this script)).

#### Arguments

| **Param**       | **Type** | **Description**                                |
|-----------------|----------|------------------------------------------------|
| `template_string`   | `string` | A string template which follows [`printf`](https://cplusplus.com/reference/cstdio/printf/) formatting rules. In stock files, this is normally an index to a template string in a `.dat` file, such as `"$1231"` (found in `engine.dat`). |
| `replacement`  | `<various>` | A replacement for the symbol contained in `template_string`. The type of value passed should match the symbol type in the string, see [`printf`](https://cplusplus.com/reference/cstdio/printf/). |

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
- [`Message_FormatF<arg_types>`](Function;-Message_FormatF)
- [`Subtitle_Message_Handlerw`](Function;-Subtitle_Message_Handlerw)
- [Function Reference](Function-Reference)