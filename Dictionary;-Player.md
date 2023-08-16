💡 This definition is pulled from a larger [tutorial](Tutorial;-Custom-Coding#players).

**In the scripts, we only talk about a player's _index_, which is a `number` type.**

Players are a predefined list, as set out in the `.level` file (although not all of the available player slots need be filled).

Player `0` will _always_ be 'Player One', i.e

- the human player during campaign missions
- the host of a multiplayer game

Just as with sobgroups, you can only interact with players indirectly using their _player index_ (or player id).

```lua
Player_GrantAllResearch(0); -- grants all unrestricted research items to player 0
```

Unlike sobgroups, there is no way to manually create or destroy players.