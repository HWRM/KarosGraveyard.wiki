**Homeworld Remastered Karos Graveyard** : [UserFunctionPlayer\_RestrictAllResearch](UserFunctionPlayer_RestrictAllResearch)

\-------------------------------------------------------------------------------  
\-- restricts all research for a player  
\--  
function Player\_RestrictAllResearch(iPlayer)  
    local iRace = Player\_GetRace(iPlayer) + 1  
    dofilepath(\[\[data:scripts/race.lua\]\])  
    dofilepath(\[\[data:scripts/building and research/\]\] .. races\[iRace\]\[1\] .. \[\[/research.lua\]\])  
    for i, iCount in research do  
        Player\_RestrictResearchOption(iPlayer, iCount.Name)  
    end  
end

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
