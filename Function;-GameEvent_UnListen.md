GameEvent_UnListen(<iEventID>)

<iEventID>: integer, the index of the game event.
This function cancel the registration of a game event.
Note that, if you try to run this function with a game event that hasn’t been registered with any callback function, it seems that in HWRM v1.30, the game will crash, while in HWRM v2.x, it will just generates a warning in your game log.

And here’s some special about the callback functions using in this game event system:
Different from those functions used in Rule_Add(), these callback functions can receive 2 parameters. Most time those parameters will be just empty strings, but if you are using events about SalCap or Dock, they’ll actually be the names of 2 temp Sobgroups. In SalCap events, these Sobgroups will be the salvager and the salvaged ship. In Dock events, these Sobgroups will be the docking ships (like a fighter) and the ships being docked (like the mothership).