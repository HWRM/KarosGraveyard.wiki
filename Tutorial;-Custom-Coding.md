# Custom Code

- [Using Customcode](#using-customcode)
- [Example](#example-auto-repair-vettes)
- [Unique Advantages of Customcode](#unique-advantages)
- [SobGroups & Players](#functions-sobgroups-and-players)

Custom code refers to scripts which are invoked for _ships_ during gametime. This is an extremely powerful tool which allows you have a ship call any arbitary script at various points in its lifetime.

Any mod code is by definition 'custom code', but these ship-scripts in particular are known as custom code due to how the code and ship are linked, which is using the function [`addCustomCode`](Function;-addCustomCode)

To avoid being ambiguous, I'll just call it 'customcode', all one-word.

**💡 If you're doing any scripting for this game, make sure to add the `-luatrace` flag in launch options!** This causes useful output to be generated in `C:\Program Files (x86)\Steam\steamapps\common\Homeworld\HomeworldRM\Bin\Release\HwRM.log`.

## Using customcode

To hook a ship up with its own customcode, we need to tell it where to find some specific functions, which are the four main 'hooks'.

Using the Hiigaran Torpedo Frigate as an example, let's put our customcode right besides the ship definition (this is how the stock files do it, but its not strictly necessary).

```
ship
|- hgn_torpedofrigate
   |- hgn_torpedofrigate.lua
   |- hgn_torpedofrigate.ship
```

Our new script is the `hgn_torpedofrigate.lua` file. We can call it anything we want, actually, but the stock files do it like this, so let's copy them for now.

In `hgn_torpedofrigate.lua`:

```lua
function load()
end

function create(group, player_index, ship_id)
end

function update(group, player_index, ship_id)
end

function destroy(group, player_index, ship_id)
end
```

In order:

- `load`: Generally not so useful, load accepts no parameters and appears to run during the loading screen. The best we can do here is to create a sobgroup or something.
- `create`: The first of the big three, `create` is called when a level finishes loading and a ship is spawned, or when a ship is constructed, or is manually spawned in through a script.
- `update`: Possibly the most useful of all, `update` is called periodically (with an interval we can configure in the `.ship` file), and recieves the same parameters as `create`
- `destroy`: Finally, `destroy` is called only when a ship dies, and again receives the same params.

The parameters these functions recieve are what allows us to interact with a single ship/squad:

1. `group`: usually called `CustomGroup` in the stock files, this group contains only the callee ship (and its squadron mates)
2. `player_index`: or `playerIndex` in the stock files, is the player index of the owner of this ship
3. `ship_id`: this is the internal id of the ship, we can use this to create further unique sobgroups for example

All of this is set up in the `hgn_torpedofrigate.ship` file:

```lua
-- stuff...

addCustomCode(NewShipType, "data:ship/hgn_torpedofrigate/hgn_torpedofrigate.lua", "load", "create", "update", "destroy", "hgn_torpedofrigate", 1);
```
> See [addCustomCode](Function;-addCustomCode)

In order, we pass the script location, the four hook functions, the string name of the first param (`group`), and finally we pass the interval at which the `update` hook will be called (in seconds).

**💡 When you hook a ship up with customcode, these functions will be run for _every ship of that type!_ If ten scouts are calling their `update` hook, your code will be executed ten times, once for each.**

### Example: auto-repair vettes

If you read the [next section](#unique-advantages), we will try to create a script from a more ambiguous scope, and will be _unable_ to implement the following:

- **Repair vettes which automatically repair any nearyby player ships in 2000 units radius**

**With customcode however, we can do this easily:**

```lua
-- ship/kus_repaircorvette/kus_repaircorvette.lua

function update(group, player_index, ship_id)
  SobGroup_CreateIfNotExist("closeby_player_ships");
  Player_FillProximitySobGroup("closeby_player_ships", 0, group, 2000);
  SobGroup_RepairSobGroup(group, "closeby_player_ships");
end
```
```lua
-- ship/kus_repaircorvette/kus_repaircorvette.ship

addCustomCode(NewShipType, "data:ship/kus_repaircorvette/kus_repaircorvette.lua", "", "", "update", "", "kus_repaircorvette", 1);
```

You'll notice we don't need to provide all the hooks if we don't plan to use them. We can also name the hooks and the sobgroup anything we like:

```lua
-- ship/kus_repaircorvette/kus_repaircorvette.lua

function myUpdateFunction()
  -- ...
end
```
```lua
-- ship/kus_repaircorvette/kus_repaircorvette.ship

addCustomCode(NewShipType, "data:ship/kus_repaircorvette/kus_repaircorvette.lua", "", "", "myUpdateFunction", "", "kus_repvette", 1);
```

The casing _does_ matter!

## Unique advantages

Customcode is _extremely_ useful! Most of the reason is that it lives in a _gametime_ scope, meaning any code we run in here will have access to the current state of the game in the moment it's run, which happens on events like ship creation, but most commonly through periodically invoked functions we can pass to the game.

Customcode is not unique here; any mission scripts (where mission 'rules' are defined) are also gametime scripts, although these two types can't directly communicate with eachother. This is because they belong to different _'Scopes'_.

> A workaround for this can be found [here](Tutorial;-Sharing-State-Between-Scopes), however.

**💡 Customcode's _unique_ benefit is that it allows the script being called to interact with the callee ship directly (or as close as can be). This is _possible_ in other scopes, but not for every scenario.**

For example, the 'rules' scope is able to pick out an individual if there is only one of that ship on the map:

```lua
-- creates a new sobgroup called 'player_mothership'
SobGroup_Create("player_mothership");
-- fill group 'player_mothership' with ships from player '0', of type 'hgn_mothership'
Player_FillShipsByType("player_mothership", 0, "hgn_mothership");
```

Even in this _most basic_ case, just selecting a ship is only possible _indirectly_ through filtering by some property that ship might have. In this case, we filter all the player 0 (human player) ships by their type property.

As you try to perform more complex selections, everything starts to fall apart. Let's say I want any repair corvettes alive right now to search within 2000 units of themselves (as _indiviudals_) and to repair any damaged ships in that radius.

We might try:

```lua
-- creates a new sobgroup called 'player_repairs'
SobGroup_Create("player_repairs");
-- fill group 'player_repairs' with ships from player '0', of type 'kus_repaircorvette'
Player_FillShipsByType("player_repairs", 0, "kus_repaircorvette");

-- creates a new sobgroup called 'closeby_player_ships'
SobGroup_Create("closeby_player_ships");
-- get player ships within 2000 units of 'player_repairs', store them in 'closeby_player_ships'
Player_FillProximitySobGroup("closeby_player_ships", 0, "player_repairs", 2000);
-- give them the repair command (they will start repairing any damaged ships)
SobGroup_RepairSobGroup("player_repairs", "closeby_player_ships");
```

Sounds good on paper, but there is a fatal flaw: we selected _all_ the player repair vettes, and put them into a 'SobGroup'. Sobgroups are simply collections ('groups') of ships which you can only indirectly manipulate via the available `SobGroup_` functions.

The flaw was this:

```lua
Player_FillProximitySobGroup("closeby_player_ships", 0, "player_repairs", 2000);
```

This function will return damaged player ships in a 2000 unit radius... of the _centerpoint of the whole sobgroup!_. This is likely somewhere totally unrelated to what you had in mind, or any individual repair vette.

![image](https://user-images.githubusercontent.com/17747768/174634795-9e827ba6-2667-4efc-a4f1-339cf8b2cfe1.png)

Since individuals cannot be selected reliably normally, and customcode allows us to interact with the host ship individually, it is a unique perk. [There are some workarounds](Dictionary;-SobGroup#trying-to-select-a-ship-instead-of-a-group), but customcode is certainly the cleanest solution.

See this problem solved with customcode [above](#example-auto-repair-vettes).

## Functions, SobGroups, and Players

There are two main entities to understand when coding mission scripts or customcode, and those are [SobGroups](Dictionary;-SobGroup) and Players.

Interacting with these objects is achieved through the large stock library of functions, _the majority_ of which are documented here on Karos (use the search panel on the right side).

Note that Karos is not _exhaustive_ in its coverage. See the full list of `SobGroup_` functions [here](https://gist.github.com/Novaras/1e533fb71b97d677fbac36b9355c413f), for example.

### SobGroups

A **SobGroup** (or just 'sobgroup'), is an in-engine collection of ships. As a modder, you cannot interact _directly_ with ships, only sobgroups. As such, most functions which can manipulate ships during gametime are prefixed with `SobGroup_`. (A full list can be found [here](https://gist.github.com/Novaras/1e533fb71b97d677fbac36b9355c413f).) In reality you never truly interact with sobgroups _either_; all we really get is a string with the _name_ of the group:

```lua
SobGroup_Create("my-sobgroup");
```

Here we named a new group, 'my-sobgroup'. Further sobgroup calls will need this name in order to know which group they need to interact with.

```lua
-- its useful to store a name in a variable so we can reuse it without typing it out exactly:
local name = "my-sobgroup";

SobGroup_Create(name); -- make the new group
SobGroup_FillShipsByType(name, "Player_Ships0", "hgn_torpedofrigate"); -- fill it with player 0 ships of this type
SobGroup_SetHealth(name, 0.1); -- set the health of all ships in the group to 0.1 (10% health)
-- etc..
```

Note that these functions are extremely picky about their arguments: if you pass too few, or the wrong types, the whole script will crash on that line (the game will continue running normally). To detect stuff like this, make sure to use the `-luatrace` launch option.

Trying to use a group which doesn't exist will naturally also not work.

Groups can be created in different places:

- in `.level` files using [`createSOBGroup`](Function;-createSOBGroup) (before the game sim is running)
- in mission scripts using [`SobGroup_Create`](Function;-SobGroup_Create) (during game sim)
- in ship scripts (customcode) using [`SobGroup_Create`](Function;-SobGroup_Create) (during game sim)

**You should note**, however, that mission scope is able to access groups defined in the `.level`, but customcode is NOT able to access these groups! In fact, customcode and mission (/level) are isolated environments.

#### Persistent State

All customcode scripts _share the same scope_, and _state is persisted between `update` calls._

State persistance is extremely useful:

```lua
previous_hp = 1; -- 1 on creation (100%)

function update(group, player_index, ship_id)
  -- get the current HP of this ship
  local current_hp = SobGroup_GetHealth(group);
  -- if we have less health this update than last time...
  if (current_hp < previous_hp) then
    -- if we aren't currently cloaked...
    if (SobGroup_IsCloaked(group) ~= 1) then
      -- cloak!
      SobGroup_CloakToggle(group);
    end
  end

  -- update the value each update
  previous_hp = current_hp;
end
```

There is a _lot_ more to be said about sobgroups and scripting, but I'll cover those in a different tutorial.

### Players

Players are a predefined list, as set out in the `.level` file.

Player `0` will _always_ be 'Player One', i.e

- the human player during campaign missions
- the host of a multiplayer game

Just as with sobgroups, you can only interact with players indirectly using their _player index_ (or player id).

```lua
Player_GrantAllResearch(0); -- grants all unrestricted research items to player 0
```

Unlike sobgroups, there is no way to manually create or destroy players, although killing all a players ships is easy:

```lua
Player_Kill(0); -- 'kills' player 0, and all their ships
```

This player still exists, but is considered 'dead'.

There is significant overlap between player and sobgroup when it comes to ship selection etc:

```lua
function update(group, player_index, ship_id)
  local player_torps = "torps-group";

  SobGroup_CreateIfNotExist(player_torps);
  SobGroup_Clear(player_torps);
  Player_FillShipsByType(player_torps, 0, "hgn_torpedofrigate");
end
```