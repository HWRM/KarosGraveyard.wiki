**Homeworld Remastered Karos Graveyard** : [UserFunctionSobGroup\_SplitGroup](UserFunctionSobGroup_SplitGroup)

**SobGroup\_SplitGroup(\<sSobGroupOut\>, \<sSobGroupToSplit\>, \<iNumberToSplit\>)**  
  
**Description**  

Splits \<sSobGroupToSplit\> into max(\<iNumberToSplit\>, SobGroup\_Count(\<sSobGroupToSplit\>)) individual sobgroups.  
Returns the number of sobgroups created, which can then be accessed via "sSobGroupOut"..0, "sSobGroupOut"..1, ... "sSobGroupOut"..[ReturnedValue](ReturnedValue)

  

Sobgroups are numbered in order of increasing distance from the center of the group, i.e. Sobgroup 0 is the closest to the center, etc.

  
**Example**  

`SobGroup_SplitGroup("AttackerSob", "allEnemySob", SobGroup_Count("allEnemySob"))`

  
**Arguments**  

**\<sSobGroupOut\>**:  
**\<sSobGroupToSplit\>**:  
**\<iNumberToSplit\>**:

  
**Notes**  

Individual sobgroups are accessed by **"SobGroupOut"..\<iIndex\>**, where \<iIndex\> is the index number of the sobgroup, starting with 0.  
Will return multiple ships in a single sobgroup if:  

1.  they are in a squadron (i.e. a wing of fighters), or
2.  they happen to be the same distance (within 1 meter) from the sobgroup's average position.
3.  there are only two ships in sSobGroupToSplit

Try rerunning **SobGroup\_SplitGroup()** on the returned sobgroup if higher accuracy is desired.

  
**Declaration**  
  

function SobGroup\_SplitGroup(SobGroupOut, SobGroupToSplit, NumberToSplit)  
    -- function created by Apollyon470  
    local index = 0  
    local distance = 0  
    local bool = 0  
    local SobNum = 0  
    SobGroup\_Create("TempSobGroup")  
    SobGroup\_Clear ("TempSobGroup")  
    SobGroup\_Create("TempSobGroup1")  
    SobGroup\_Clear ("TempSobGroup1")  
    SobGroup\_SobGroupAdd ("TempSobGroup", SobGroupToSplit)  
    if ( SobGroup\_Empty (SobGroupToSplit) == 1 ) then  
        return 0  
    end  
    if ( NumberToSplit \> SobGroup\_Count(SobGroupToSplit) ) then  
        NumberToSplit = SobGroup\_Count(SobGroupToSplit)  
    end  
    while (index \< NumberToSplit ) do  
        bool = 0  
        -- in the interests of resource saving, we start with a search band of 625  
        interval = 625  
        while (bool == 0) do  
            distance = distance + interval  
            -- something went wrong.  Please tell me, or have a go at fixing it yourself.  
            if (interval \> 3000000) then  
                bool =1  
                return SobNum  
            end  
            SobGroup\_FillProximitySobGroup ("TempSobGroup1", "TempSobGroup", SobGroupToSplit, distance)             
            if (SobGroup\_Empty("TempSobGroup1") == 1)then  
                -- get the next interval  
            else  
                if (SobGroup\_Count("TempSobGroup1") \> 1) then  
                    -- too many ships, reduce interval  
                    if (interval == 1) then  
                        -- Screw it\! chunk 'em all in the same sobgroup  
                        SobGroup\_Create(SobGroupOut .. tostring(SobNum))  
                        SobGroup\_Clear (SobGroupOut .. tostring(SobNum))  
                        SobGroup\_SobGroupAdd (SobGroupOut .. tostring(SobNum), "TempSobGroup1")  
                        SobGroup\_Create("tempsob")  
                        SobGroup\_FillSubstract("tempsob", "TempSobGroup", SobGroupOut .. tostring(SobNum))  
                        SobGroup\_Clear ("TempSobGroup")  
                        SobGroup\_SobGroupAdd ("TempSobGroup", "tempsob")  
                        bool = 1  
                    else  
                        distance = distance - interval  
                        interval = interval / 5  
                    end  
                else  
                    -- we got one\! add it to the list\!  
                    SobGroup\_Create(SobGroupOut .. tostring(SobNum))  
                    SobGroup\_Clear (SobGroupOut .. tostring(SobNum))  
                    SobGroup\_SobGroupAdd (SobGroupOut .. tostring(SobNum), "TempSobGroup1")  
                    SobGroup\_Create("tempsob")  
                    SobGroup\_FillSubstract("tempsob", "TempSobGroup", SobGroupOut .. tostring(SobNum))  
                    SobGroup\_Clear ("TempSobGroup")  
                    SobGroup\_SobGroupAdd ("TempSobGroup", "tempsob")  
                    bool = 1  
                end  
            end             
        end  
        index = index + SobGroup\_Count(SobGroupOut .. tostring(SobNum))  
        SobNum = SobNum + 1  
    end  
    return SobNum  
end

  
**Authors**  

- [Apollyon470](Apollyon470)

  
**Related Pages:**  

[UserFunctionReference](UserFunctionReference)

# Comments

I don't understand the description.

\-- [MiKail](MiKail) (2004-02-22 16:45:32)

Why not return the names of the created groups too? Lua supports multiple return values from a function.

\-- [ThoughtProcess](ThoughtProcess) (2004-02-25 16:54:35)

"Why not return the names of the created groups too?"\<br /\>  
I assume because he used it in "while loops" to control individual ships.\<br /\>  
\<br /\>  
"I don't understand the description."\<br /\>  
It splits a [SobGroup](SobGroup) into individual [SobGroups](SobGroups). So 5 ships in [SobGroupA](SobGroupA) become [SobGroupB0](SobGroupB0) to [SobGroupB4](SobGroupB4). Thus allowing you to do ..whatever.. to the ships individually, instead of as a group. The function also returns the number of the split [SobGroups](SobGroups) it created to whatever process called it.

\-- [GreyGhost](GreyGhost) (2006-06-08 14:12:12)

Thanks for the info\!

\-- [MiKail](MiKail) (2006-07-03 01:26:17)

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
