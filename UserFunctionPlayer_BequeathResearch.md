**Homeworld Remastered Karos Graveyard** : [UserFunctionPlayer\_BequeathResearch](UserFunctionPlayer_BequeathResearch)

**Description**  
Transfers all of [Player1](Player1)'s completed research to [Player2](Player2).  
  

function Player\_BequeathResearch(iPlayer1, iPlayer2)  
    local iRace1 = Player\_GetRace(iPlayer1) + 1  
    local iRace2 = Player\_GetRace(iPlayer2) + 1  
    if (iRace1 == iRace2) then  
        dofilepath(\[\[data:scripts/building and research/\]\] .. races\[iRace1\]\[1\] .. \[\[/research.lua\]\])  
        for k, iCount in research do  
            if ((Player\_HasResearch(iPlayer1, iCount.Name) == 1) and (Player\_HasResearch(iPlayer2, iCount.Name) == 0)) then  
                Player\_GrantResearchOption(iPlayer2, iCount.Name)  
            end  
        end  
    else  
        print("Player" .. iPlayer1 .. " and Player" .. iPlayer2 .. " are of different races.")  
    end  
end

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
