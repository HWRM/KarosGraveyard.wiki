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

**❌ There is [no way to select an individual ship](Tutorial;-Custom-Coding#unique-advantages) unless you can filter for it exactly.**

The exception will be when using customcode, as the hook functions first argument will be a group with only the callee ship inside (_unless_ that ship is in a squadron i.e Hiigaran interceptors).

In general, you are expected to only perform group actions on the members of a SobGroup. Given a group with ships inside, there is **no way to iterate over them**, nor is there any way to, say, pick the 'first' of these ships. Such a thing is not possible:

```lua
-- say we have a group 'my-group' with some ships inside

for _, ship in SobGroup_Members('my-group') do -- this function doesn't exist :(
  -- ...
end
```

Many solutions have been cooked up by modders:
- One of the oldest is [`SobGroup_SplitGroup`](UserFunction;-SobGroup_SplitGroup)
- A framework like [`modkit`](https://github.com/Novaras/modkit/tree/master)
  - modkit works by forcing _every_ ship to have [customcode](Function;-addCustomCode) hooks, and keeps a global record of these ships, allowing them to be selected and modified as individuals