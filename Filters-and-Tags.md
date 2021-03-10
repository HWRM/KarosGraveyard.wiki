# Filters and Tags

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
Tags referenced here are only used during the initial loading phase of the game. Found in `data\scripts\<racename>.lua`

#### Example
```lua
ExtFilter = "races_gbx,races_hw2,races_hgn,races_hwrm,races_dm,races_dm_hw2,races_gbx_hwrmc"
```

## Tags
#### Description
Tags referenced here are only used once an asset has passed the ExtFilter check and will be used in-game. Found in `data\scripts\<racename>.lua`

#### Example
```lua
Tags = "race_gbx,race_hw2,race_hgn,race_hwrm,race_dm,race_dm_hw2,race_gbx_hwrmc"
```

## Level_Pass_Tags


## Race_Pass_Tags


## Race_Paths


## SG_Pass_Tags
#### Description
Tags referenced here are used to filter strike groups. Found in `data\scripts\<racename>.lua`

#### Example
```lua
SG_Pass_Tags = "sgf_common,sgf_hgn"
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