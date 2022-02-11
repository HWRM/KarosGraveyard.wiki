# Custom Code

- [Using Customcode](#using-customcode)
- [Example](#example-auto-repair-vettes)
- [Unique Advantages of Customcode](#unique-advantages)
- [Resources](#functions-sobgroups-and-players)

Custom code refers to scripts which are invoked by _ships_ during gametime.

Any mod code is by definition 'custom code', but these ship-scripts in particular are known as custom code due to how the code and ship are linked, which is using the function:

```lua
addCustomCode
```

To avoid being ambiguous, I'll just call it 'customcode' all one-word.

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
- `update`: Possibly the most useful of all, `update` is called periodically (with a period we can set), and recieves the same parameters
- `destroy`: Finally, `destroy` is called only when a ship dies

The parameters these functions recieve are where the magic happens:

1. `group`: usually called `CustomGroup` in the stock files, this group contains only the callee ship (and its squadron mates)
2. `player_index`: or `playerIndex` in the stock files, is the player index of the owner of this ship
3. `ship_id`: this is the internal id of the ship, we can use this to create further unique sobgroups for example

All of this is set up in the `hgn_torpedofrigate.ship` file:

```lua
-- stuff...

addCustomCode("data:ship/hgn_torpedofrigate/hgn_torpedofrigate.lua", "load", "create", "update", "destroy", "hgn_torpedofrigate", 1);
```
> See [addCustomCode](Function;-addCustomCode)

In order, we pass the script location, the four hook functions, the string name of the first param (`group`), and finally we pass the interval at which the `update` hook will be called (in seconds).

### Example: auto-repair vettes

If you read the [next section](#unique-advantages), we will try to create a script from a more ambiguous scope, and will be unable to implement the following:

- **Repair vettes which automatically repair any nearyby player ships in 2000 units radius**

With customcode however, we can do this easily:

```lua
-- ship/kus_repaircorvette/kus_repaircorvette.lua

function update(group, player_index, ship_id)
  Player_FillProximitySobGroup("closeby_player_ships", 0, group, 2000);
  SobGroup_RepairSobGroup(group, "closeby_player_ships");
end
```
```lua
-- ship/kus_repaircorvette/kus_repaircorvette.ship

addCustomCode("data:ship/kus_repaircorvette/kus_repaircorvette.lua", "", "", "update", "", "kus_repaircorvette", 1);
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

addCustomCode("data:ship/kus_repaircorvette/kus_repaircorvette.lua", "", "", "myUpdateFunction", "", "kus_repvette", 1);
```

The casing _does_ matter!

## Unique advantages

Customcode is _extremely_ useful! Most of the reason is that it lives in a _gametime_ scope, meaning any code we run in here will have access to the current state of the game in the moment it's run, which happens on events like ship creation, but most commonly through periodically invoked functions we can pass to the game.

Customcode is not unique here, any mission scripts (where mission 'rules' are defined) are also runtime scripts, although these two types can't directly communicate with eachother. This is because they belong to different _'Scopes'_.

> A workaround for this can be found [here](Tutorial;-Sharing-State-Between-Scopes), however.

Customcode's _unique_ benefit is that it allows the script being called to interact with the callee ship directly (or as close as can be). This is _possible_ in other scopes, but not for every scenario.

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

-- get player ships within 2000 units of 'player_repairs'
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

Since individuals cannot be selected reliably normally, and customcode allows us to interact with the host ship individually, which is a unique perk. See this problem solved with customcode [above](#example-auto-repair-vettes).

### Functions, SobGroups, and Players

There are two main entities to understand when coding mission scripts or customcode, and those are [SobGroups](Dictionary;-SobGroup) and Players.

Interacting with these objects is achieved through the large stock library of functions, _the majority_ of which are documented here on Karos (use the search panel on the right side).

Note that Karos is not _exhaustive_ in its coverage. See the full list of `SobGroup_` functions [here](https://gist.github.com/Novaras/1e533fb71b97d677fbac36b9355c413f), for example.
