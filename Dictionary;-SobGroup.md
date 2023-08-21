# SobGroup

💡 This definition is pulled from a larger [tutorial](Tutorial;-Custom-Coding#sobgroups).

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
> 💡 `"Player_Ships0"` is a [predefined group](Dictionary;-Player_Ships)

### Trying to select a ship instead of a group

You can use [`SobGroup_FillShipsByIndexRange`](Function;-SobGroup_FillShipsByIndexRange) to split a group of ships into a table. Alternatively, the first argument in a call to [a customcode hook](Function;-addCustomCode) will contain the individual callee ship (_unless_ that ship is in a squadron i.e Hiigaran interceptors).

- A framework like [`modkit`](https://github.com/Novaras/modkit/tree/master)
  - modkit works by forcing _every_ ship to have [customcode](Function;-addCustomCode) hooks, and keeps a global record of these ships, removing the need to manually split sobgroups into ship tables