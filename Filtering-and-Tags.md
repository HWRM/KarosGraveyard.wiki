# Filtering and Tags

## PassFilter
#### Description
Tags referenced here are used to determine if an asset will be used in-game. Found in `data\scripts\configfilters.lua`

#### Example
```lua
PassFilter="rules_dm,levels_dm"

```

## FailFilter
#### Description
Tags referenced here are used to determine if an asset will not be used in-game. Found in `data\scripts\configfilters.lua`

#### Example
```lua
FailFilter="rules_dm_hw1,rules_dm_hw2"
```

## ExtFilter
#### Description
Tags referenced here are only used during the initial loading phase of the game.

#### Example
```lua
ExtFilter = "races_gbx,races_hw2,races_hgn,races_hwrm,races_dm,races_dm_hw2,races_gbx_hwrmc"
```

## Tags
#### Description
Tags referenced here are only used once an asset has passed the ExtFilter check and will be used in-game.

#### Example
```lua
Tags = "race_gbx,race_hw2,race_hgn,race_hwrm,race_dm,race_dm_hw2,race_gbx_hwrmc"
```

## SG_Pass_Tags
#### Description
Tags referenced here are used to filter strike groups.

#### Example
```lua
SG_Pass_Tags = "sgf_common,sgf_hgn"
```

#### Notes
- [Just Say No To Hacked Files - Gearbox Forums](https://forums.gearboxsoftware.com/t/mod-filtering-just-say-no-to-hacked-files/539459)

#### Scope

#### Related Pages

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Initial  

***

As of the 8/13 patch there’s a new way for Mods to control what content a user sees when enabling their mod.
Many files have a new element called ‘ExtFilter’, which defines the tags those files expose to the initial external filtering code.
External filtering can be achieved based on these tags in 2 ways… One is safe for Mods, the other is for testing and development:
Command Line Filtering
-extPassFilter=xxx,yyy,zzz
-extFailFilter=xxx,yyy,zzz
These define the pass and fail tag filters for the game’s execution… adding to any existing values already set or loaded elsewhere.
ConfigFilters.lua
-- Data:\Scripts\ConfigFilters.lua
PassFilter="xxx,yyy,zzz"
FailFilter="xxx,yyy,zzz"
This file can be included in any Mod (though Mods of Mods may want to stay clear), and also defines the pass and fail tag filters - it is additive, so it can work with the Command-Line flags during testing, etc.
How Filtering Works
Filtering by tag is used all over the engine now, not just in loading various content scripts - so this logic applies more than only here. However, this is a reasonable place to explain it.
When we have an asset (script, race, level, levels, etc) with some sort of tags (or none!) defined, and they are filtered, this is what happens:
Asset tags: aaa,bbb,ccc,zzz
Pass tags: aaa,bbb
Fail tags: xxx
So - We test for any pass tags that match. If there is no Pass tags values, all assets match. If an asset has no tags, it fails (it didn’t match). In this case, we pass the asset due to aaa & bbb. Then, we apply a test for the Fail tags, if any tag matches, this filtering attempt fails. In this case, the asset doesn’t have xxx, so it still passes.
Because the logic is very basic, it can be important to make tags very atomic - basic tags, combinations, tags with detail and tags with general classifications. That way, when something need to say ‘only humans for player one’ - the data required for that exists. We were very careful with our tags, so they should act as reasonable examples in that case.
Just as Props files are all found and ready from any required folder (so you can add an extra file instead of editing an existing file) - tags can be placed in a Tags subfolder - though this doesn’t impact the ExtFilter logic.
In the near future it is likely that all extra files (Props/Tags/etc) will be allowed to have their own ExtFilters values to add extra granularity.


***
PassFilter="race_bs,rules_dm,levels_dm"
FailFilter="rules_dm_hw1,rules_dm_hw2"

***

Okay, almost anything can have tags. If they aren’t there, they don’t happen - so don’t be confused, it may simply be that some things don’t have tags at the moment… and we didn’t just leave empty files around.
So, some notes:
ExtFilter=“xxx,yyy,zzz” are tags that are ONLY used during the initial bootstrap and gather phase of the game. Once. It finds a file (levels, rules, race) it checks that file’s ExtFilter tags against the ones specified in the ConfigFilters file, OR the command-line flags I already covered.
IF the file is able to pass those tests, we load it, for whatever purpose it is designed. At that point, it gathers all of the ‘base’ Tags and Props we can find. ‘base’ means that this file base folder is checked for Tags and Props folders, and those as scanned for .lua files with the right properties.
For some things (Ships/Resources/Races) - when one of those types is needed and a GR has been activated (basically during a level load, or game setup screen) - additional folders specified by Race_Path are checked for additional Tags and Props folders.
Notice, NONE of the Tags/Props folders have jack to do with ExtFilter… those are things we care about if we choose to use that asset, and nothing else.
