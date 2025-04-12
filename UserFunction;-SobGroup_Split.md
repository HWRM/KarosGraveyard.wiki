## **SobGroup_Split(\<group\>, \<granularity\>)**

By [Novaras](https://github.com/Novaras) aka [Fear](discordapp.com/users/159089740874776576)

#### Requires

- [`SobGroup_Fresh`](UserFunction;-SobGroup_Fresh)
- [`SobGroup_Clone`](UserFunction;-SobGroup_Clone)

### Description

_Splits_ a given `group` into a table of subgroups. The size of the subgroups is optionally given by `granularity`.

[**This is very useful for many situations!**](Dictionary;-SobGroup#common-pitfalls)

Makes use of [`SobGroup_FillShipsByIndexRange`](Function;-SobGroup_FillShipsByIndexRange).

### Definition

```lua
--- _Splits_ a given `group` into a table of subgroups. The size of the subgroups is given by `granularity`, default `1`.
---
---@param group string
---@param granularity? integer
---@return string[]
function SobGroup_Split(group, granularity)
	granularity = granularity or 1;

	if (SobGroup_Count(group) <= granularity) then
		local subgroup = SobGroup_Clone(group);
		return { [1] = subgroup };
	end

	---@type string[]
	local subgroups = {};

	for i = 0, SobGroup_Count(group) - granularity, granularity do
		local subgroup = SobGroup_Fresh();
		SobGroup_FillShipsByIndexRange(subgroup, group, i, granularity);
		subgroups[i + 1] = subgroup;
	end

	return subgroups;
end
```

> 📚 See: [`Sobgroup_Fresh`](UserFunction;-SobGroup_Fresh) and [`SobGroup_Clone`](UserFunction;-SobGroup_Clone)

### Example

Here we can tell individual ships to look around themselves to a given search radius, and attack enemy ships in that radius. [This is not possible without some kind of sobgroup splitting function](Dictionary;-SobGroup#common-pitfalls), outside of ideal scenarios where you can be sure only one ship satisfies some selection predicate i.e 'ships of type `hgn_mothership` etc.

```lua
local this_player_idx = 0;
local original_group = SobGroup_Clone("Player_Ships" .. this_player_idx);
local subgroups = SobGroup_Split(original_group); -- granularity = 1, so subgroups should only host one ship each

local close_distance = 10000;
for _, subgroup in subgroups do
  local close_enemies = SobGroup_Fresh();
  for player_index = -1, 7 do -- all possible player indices
    local same_player = player_index == this_player_index;
    local allied = AreAllied(player_index, this_player_index) == 1;

    if (not same_player and not allied) then -- except for this player & their allies since we won't attack those...
      local close_player_ships = SobGroup_Fresh();
      -- put into `close_player_ships` any ships belonging to `player_index` which are within `close_distance` to `subgroup`:
      Player_FillProximitySobGroup(close_player_ships, player_index, subgroup, close_distance);
      -- then add the contents of `close_player_ships` to the larger `close_enemies` group:
      SobGroup_SobGroupAdd(close_enemies, close_player_ships);
    end
  end

  -- finally tell ships in `subgroup` belonging to `this_player_idx` to attack ships in `close_enemies`
  SobGroup_Attack(this_player_idx, subgroup, close_enemies);
end
```

#### Arguments

| **Param**     | **Type**  | **Description**                                                       |
|---------------|-----------|-----------------------------------------------------------------------|
| `group`       | `string`  | The name of the new group which will be copied to.                    |
| `granularity` | `number?` | Integer indicating the amount of ships per subgroup. Defaults to `1`. |

### Returns

`table<integer, string>`

The keys are whatever index the [`SobGroup_FillShipsByIndexRange`](Function;-SobGroup_FillShipsByIndexRange) happened to give, and the values are the subgroups.

### Related Pages

- [`SobGroup_FillShipsByIndexRange`](Function;-SobGroup_FillShipsByIndexRange)
- [Dictionary; SobGroup](Dictionary;-SobGroup)