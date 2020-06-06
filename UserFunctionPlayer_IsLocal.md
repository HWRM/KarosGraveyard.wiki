**Homeworld Remastered Karos Graveyard** : [UserFunctionPlayer\_IsLocal](UserFunctionPlayer_IsLocal)

**Player\_IsLocal()**  
  
**Description**  

Returns true if the player is the local player.

  
**Example**  

```lua
if (Player_IsLocal(iPlayer) == 1) then
Subtitle_Message("Display this text.", 30)
end
```

  
**Arguments**  

**\<iPlayer\>**: the index number of the player.

  
**Definition**  

```lua
-------------------------------------------------------------------------------
-- Returns true if the player is the local player.
--
function Player_IsLocal(iPlayer)
    if (iPlayer == FE_GetCurrentPlayerIndex()) then
        return 1
    else
        return 0
    end
end
```

  
**Related Pages**  

[User-Function Reference](UserFunctionReference)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
