# Filters and Tags
## Filters
### Description
To enable the usage of filters, you must create a file called "configfilters.lua" in `data\scripts\`. There are 2 things that you you can put in the file, the first being a PassFilter and the second being a FailFilter. **If you have a PassFilter, anything that's not in the pass filter will FAIL.**

### **If you are going to use filters, always add "sgf_gbx,sgf_hwrm" to the PassFilter list, or Homeworld will crash randomly.**

Filters are used to determine if an asset will be loaded by the engine. Filters are found usually at the top of a file, in the format ``ExtFilter = "..."``. They are found in races, levels, campaigns & strike groups. You could have, for example, ``ExtFilter = "myCustomCampaign"``, and in your configfilters.lua file you would have a ``PassFilter = "myCustomCampaign, sgf_gbx, sgf_hwrm"`` Found in `data\scripts\configfilters.lua`

### PassFilter
This is used to tell the engine to load content.

### FailFilter
This is used to tell the engine to not load content

#### Example
```lua
PassFilter="myCustomCampaign,sgf_gbx,sgf_hwrm" -- Enables custom campaign and required strike groups (to avoid a crash)
FailFilter="levels_dm,levels_hw1,levels_dm_hw1" -- Disables default homeworld levels
```

## Tags
### Description
Tags can be applies to races, for example the default Homeworld deathmatch and deathmatch homeworld 1 races only gamerules, one gamerule uses all the homeworld races and another gamerule uses only 2 factions, all races would have a tag ``"race_dm"``, and add another tag to the homeworld 1 races called ``"race_dm_hw1"``, and in your 4 races gamerule you would add ``Race_Pass_Tags = "race_dm"`` and in the hw1 races gamerule you would add ``"race_dm_hw1"``. This tells the rules to only load races with the tag ``"race_dm_hw1"``.


### Race_Pass_Tags 
Applies to races

### Level_Pass_Tags
Applies to levels

### Race_Paths
Usage unknown

### SG_Pass_Tags
Applies to strike groups

```lua
SG_Pass_Tags = "sgf_common,sgf_hgn"
```

### Example
```lua
-- in scripts/rules/deathmath.lua
Race_Pass_Tags = "race_dm" -- only allows homeworld 1 races to play in this rule

-- in scripts/rules/deathmathhw1.lua -- homeworld 1 only races
Race_Pass_Tags = "race_dm_hw1" -- only allows homeworld 1 races to play in this rule
```

#### Notes
- If you are using filters and default strike groups you must add sgf_gbx and sgf_hwrm to PassFilter to avoid a spontaneous crash.
- [Just Say No To Hacked Files - Gearbox Forums](https://forums.gearboxsoftware.com/t/mod-filtering-just-say-no-to-hacked-files/539459)
- Discussion on how filters work can be found here [https://forums.gearboxsoftware.com/t/homeworld-remastered-karos-graveyard/4541584/9](https://forums.gearboxsoftware.com/t/homeworld-remastered-karos-graveyard/4541584/9) and here [https://forums.gearboxsoftware.com/t/homeworld-remastered-karos-graveyard/4541584/11](https://forums.gearboxsoftware.com/t/homeworld-remastered-karos-graveyard/4541584/11)

#### Scope

#### Related Pages

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes  