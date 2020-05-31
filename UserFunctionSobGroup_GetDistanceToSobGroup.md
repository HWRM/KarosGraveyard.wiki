**Homeworld Remastered Karos Graveyard** : [UserFunctionSobGroup\_GetDistanceToSobGroup](UserFunctionSobGroup_GetDistanceToSobGroup)

**SobGroup\_GetDistanceToSobGroup(\<sg\_Group1\>, \<sg\_Group2\>)**  
This simple little function returns the distance between two sobGroups. It can be useful when you need to assess the relative distance of ships/squadrons with a given space object. -[SunTzu](SunTzu)  
  

\-- The function returns the distance between two sobGroups (as an integer); it returns nil if either of the sobGroups is empty  
\-- Arguments: \<sg\_Group1\> and \<sg\_Group2\>, names of the sobGroups  
function SobGroup\_GetDistanceToSobGroup(sg\_Group1, sg\_Group2)  
    if SobGroup\_Empty(sg\_Group1) == 0 and SobGroup\_Empty(sg\_Group2) == 0 then  
        local t\_position1 = SobGroup\_GetPosition(sg\_Group1)  
        local t\_position2 = SobGroup\_GetPosition(sg\_Group2)  
        local li\_distance = floor(sqrt((t\_position1\[1\] - t\_position2\[1\])\*(t\_position1\[1\] - t\_position2\[1\]) + (t\_position1\[2\] - t\_position2\[2\])\*(t\_position1\[2\] - t\_position2\[2\]) + (t\_position1\[3\] - t\_position2\[3\])\*(t\_position1\[3\] - t\_position2\[3\])))  
        return li\_distance  
    else  
        return nil  
    end  
end

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
