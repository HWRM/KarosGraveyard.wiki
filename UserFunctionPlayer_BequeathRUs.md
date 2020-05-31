**Homeworld Remastered Karos Graveyard** : [UserFunctionPlayer\_BequeathRUs](UserFunctionPlayer_BequeathRUs)

**Description**  
Transfers all of Player 1's RUs to Player 2.  
  

Player\_BequeathRUs(iPlayer1, iPlayer2)  
    local Player1RU = Player\_GetRU(iPlayer1)  
    local Player2RU = Player\_GetRU(iPlayer2)  
    Player\_SetRU(iPlayer2, Player1RU + Player2RU)  
    Player\_SetRU(iPlayer1, 0)  
end

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
