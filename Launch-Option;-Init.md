### `-Init`

```
-Init <script_path>
```
```
HomeworldRM.exe -Init replay_init.lua -luatrace
```

#### Contents

- [Summary](#summary)
- [Description](#description)
- [Where the script goes](#where-the-script-goes)
- [The hook functions](#the-hook-functions)
- [Functions and values available to the script](#functions-and-values-available-to-the-script)
- [Pitfalls](#pitfalls)
- [No game UI](#no-game-ui)
- [Examples](#examples)
  - [Playing back a recorded game](#playing-back-a-recorded-game)
  - [Seeing the whole map during playback](#seeing-the-whole-map-during-playback)
- [Related Pages](#related-pages)
- [Comments](#comments)


#### Summary

- **`-Init <script_path>`** runs a Lua script in place of the front end's menus: the script picks the game setup and the game starts straight away, with no clicking through menus.
- **Where:** the path is relative to the `Bin` folder (`-Init replay_init.lua` reads `Bin\replay_init.lua`), not to the data folders. See [Where the script goes](#where-the-script-goes).
- **The script must define four hook functions,** `SCRIPT_Before`, `SCRIPT_Connect`, `SCRIPT_GameStart` and `SCRIPT_After`, which the game calls in order. See [The hook functions](#the-hook-functions).
- **The script has its own small set of functions** for the game setup (`SetGameType`, `SetCampaignLevelIndex`, `SetRecordedGame`, `SetPlayer*`, ...), and not the usual UI or game functions. See [Functions and values available to the script](#functions-and-values-available-to-the-script).
- **Its main use found so far is playing back recorded games** (from `-enablerecord`), which the stock menus no longer offer. See [Playing back a recorded game](#playing-back-a-recorded-game).
- **Mistakes in the setup crash the game** instead of showing an error. See [Pitfalls](#pitfalls).
- **The game runs without its UI:** no menus, no HUD, and no playback controls, and the fog of war stays up. See [No game UI](#no-game-ui).


#### Description

With `-Init`, the game starts as usual up to the front end, then hands control to the script instead of showing the main menu. The script sets up a game by calling setup functions (game rules, campaign mission, players, a recording to play, ...), and the game then starts it.

The script runs in its own Lua state (scope), separate from every other scope. `print` only reaches `HwRM.log` with [`-luatrace`](Command-Line-Parameters-(Launch-Options)), which makes it the easiest way to see how far a script got.


#### Where the script goes

The path is relative to the game's `Bin` folder (the folder above `Bin\Release`, where the exe is), and is read straight from disk: a script inside a `.big` file or a mod's data folder isn't found. For example:

| Launch option | File read |
| --- | --- |
| `-Init replay_init.lua` | `<install>\HomeworldRM\Bin\replay_init.lua` |
| `-Init scripts\setup.lua` | `<install>\HomeworldRM\Bin\scripts\setup.lua` |


#### The hook functions

The script must define all four as global functions; a missing one counts as a failure. The game calls them in this order:

| Hook | When | Return value |
| --- | --- | --- |
| `SCRIPT_Before()` | Once the front end has started (and again after each game, see `SCRIPT_After`). Set up the game here. | Truthy to carry on; `nil` (or a failure) ends the scripted front end. |
| `SCRIPT_Connect()` | After `SCRIPT_Before`. | Ignored; but if it's missing or raises an error, the scripted front end ends. |
| `SCRIPT_GameStart()` | Just before the game starts. | Ignored. |
| `SCRIPT_After()` | After the game. | Truthy to go round again from `SCRIPT_Before` (e.g. to run several games in a row); `nil` ends the scripted front end. |

The front end needs a player profile; if `SCRIPT_Before` returns a truthy value without one, the scripted front end ends with an error in the log. Errors are logged as `FE -- (script error) ...`.

Ending the scripted front end quits the game. A `nil` return from `SCRIPT_After` is logged as a failure (`FE -- (script error) 'SCRIPT_After' failure`) before the game quits, which is harmless.


#### Functions and values available to the script

Besides Lua's basic functions (`print` works; the full list isn't checked yet), the script's scope has these:

| Name | Use |
| --- | --- |
| `SetGameType(<rules_name>)` | Sets the game rules, by the rules file's name without `.lua` (`data:Scripts/Rules/<rules_name>.lua`), not case sensitive: e.g. `"SinglePlayer"`, `"Deathmatch"`. **Needed before most other setup** (see [Pitfalls](#pitfalls)). |
| `SetCampaignLevelIndex(<campaign>, <index>)` | Picks a campaign and the mission to play, as an index into the campaign file's `Mission` table, **starting at 1**. `<campaign>` is the campaign's name (tested with a campaign whose `.campaign` file name and `contentName` are the same, so which one it matches isn't known). |
| `SetCampaignLevel(<campaign>, <level_name>)` | Picks a campaign and the mission whose `level` is `<level_name>.level` (not case sensitive), the same as the `-startinglevel` launch option. An unknown name picks the first mission. |
| `SetCampaignLoad(<?>)` | Not confirmed yet (loading a campaign save?). |
| `SetRecordedGame(<file_name>)` | Plays back a recorded game: `<file_name>` in `Bin\Profiles\Profile<n>\playback\`. See [Playing back a recorded game](#playing-back-a-recorded-game). |
| `SetSkirmishLevel`, `SetSkirmishLoad` | Skirmish map / skirmish save; arguments not confirmed yet. |
| `GetMPScenarioCount`, `GetMPScenarioName` | Lists the multiplayer maps; arguments not confirmed yet. |
| `GetPlayerCount`, `GetPlayerLocalIndex` | Presumably the number of player slots and the local player's slot; not confirmed yet. |
| `SetPlayerToHuman`, `SetPlayerToAI`, `SetPlayerTeam`, `SetPlayerColour`, `SetPlayerName`, `SetPlayerRaceID`, `SetPlayerReady` | Player slot setup; arguments not confirmed yet. |
| `SetGameOption` | Game setup options; arguments not confirmed yet. |
| `PT_HUMAN`, `PT_AI`, `PT_MISSING`, `PT_CLOSED` | Player slot types (numbers), for the `SetPlayer*` functions. |


#### Pitfalls

These crash the game (a fatal error or an access violation, not a logged script error):

- **Calling `SetRecordedGame` without `SetGameType` first.** Call `SetGameType` before anything else.
- **Playing back a campaign recording without picking its campaign and mission** (`SetCampaignLevelIndex`): the level loader can't find the campaign's `Mission` table.
- **A mission index of `0`**: indexes start at 1, like the `Mission` table. (An index above the number of missions falls back to 1.)
- **Probably, an unknown rules name in `SetGameType`** (not tested).
- **Playing back a recording whose game settings include a name 16 or more characters long** (seen with a skirmish recording; the campaign recordings above were fine): it crashes on load in any later session, by any route, because that name isn't stored in the file properly.
- **Pressing the HUD toggle (Backspace by default) during playback**: see [No game UI](#no-game-ui).

Remove `-Init` from the launch options when done, or every launch runs the script again.


#### No game UI

With `-Init`, the game doesn't load its front-end or in-game UI screens at all (it doesn't even warn about missing screens). So during a game started this way:
- there's no HUD (taskbar, build menu, ...), and no playback controls for a recorded game;
- **pressing the HUD toggle (Backspace by default) crashes the game**, since there's no HUD to toggle;
- the fog of war stays up, and you can't select ships; only things drawn without UI screens show (e.g. the tactical overlay icons over ships);
- mods that rely on UI screens (for example to pass data between scopes) don't work.

To lift the fog, run a script in the UI scope with [`-exec`](Command-Line-Parameters-(Launch-Options)): see [Seeing the whole map during playback](#seeing-the-whole-map-during-playback).


#### Examples

##### Playing back a recorded game

`-enablerecord` records each game to `Bin\Profiles\Profile<n>\playback\temp\recGame-0-temp.rec`, replaced by the next game, so copy it elsewhere (into `playback\`, under a new name) to keep it. A recording holds the game setup and the players' commands, and playback runs the whole game again from them. So anything created by client-only Lua (e.g. ships spawned from a mod's console) isn't in the recording and won't appear in playback; ships from the level script and from player commands do.

Playback needs the same game rules, and for a campaign game the same campaign and mission. This script plays back `dogfight.rec`, a game recorded in a custom campaign `modkit_sandbox` (one mission, with the `SinglePlayer` rules):

```lua
-- Bin\replay_init.lua; launch with: -Init replay_init.lua -luatrace
started = nil

function SCRIPT_Before()
	if (started) then
		return nil -- after the playback: stop
	end
	started = 1
	SetGameType("SinglePlayer")                -- the recorded game's rules: always first
	SetCampaignLevelIndex("modkit_sandbox", 1) -- campaign games only: the campaign and mission (from 1)
	SetRecordedGame("dogfight.rec")            -- Bin\Profiles\Profile1\playback\dogfight.rec
	print("replay set up")
	return 1
end

function SCRIPT_Connect()
	return 1
end

function SCRIPT_GameStart()
	return 1
end

function SCRIPT_After()
	return nil
end
```

Recordings can contain online account session data: **don't share `.rec` files publicly.**

##### Seeing the whole map during playback

The `-Init` script itself can't lift the fog of war (its scope has no such function), but a script run by [`-exec`](Command-Line-Parameters-(Launch-Options)) can. It runs in the UI scope at the start of the game, in place of `autoexec.lua`. `FOWVis(0)` only changes what this client draws:

```lua
-- Bin\Release\replay_view.lua; launch with: -Init replay_init.lua -exec EXECUTABLE:replay_view.lua
FOWVis(0);

-- again a few seconds in, in case the game's start-up resets it; then remove the rule
function replayViewFog()
	FOWVis(0);
	Rule_Remove("replayViewFog");
end
Rule_AddInterval("replayViewFog", 3);
```


#### Related Pages

- [Command Line Parameters (Launch Options)](Command-Line-Parameters-(Launch-Options))
- [Scope](Dictionary;-Scope)


## Comments

- Confirmed in game: the script's location, the hook order (`SCRIPT_Before`, `SCRIPT_Connect`, `SCRIPT_GameStart`), `print` with `-luatrace`, the three crashes above, and playing back a campaign recording with the script above (the level loads and runs).
- Also confirmed in game: playback reproduces the recorded game (a scripted fight's ship counts, health and positions matched the recording exactly), the game quits at the end of the recording, and ending the scripted front end quits the game.
- Also confirmed in game: no UI under `-Init` (no HUD or playback controls; the HUD toggle crashes), lifting the fog with the `-exec` script above, and the long-name crash (a skirmish recording loaded fine once that name was shortened in the file).
- Recorded games can also be played back from the main menu with the game's full UI (HUD and playback controls), which the stock menus no longer offer a way to do; a page on that is to come.
- Not yet confirmed: the arguments of the `SetPlayer*`, skirmish and scenario functions, and playback of multiplayer recordings.
- Corrections welcome.
