Homeworld 2 : [UserFunctionSobGroup\_SplitGroup](UserFunctionSobGroup_SplitGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_SplitGroup(\<sSobGroupOut\>, \<sSobGroupToSplit\>, \<iNumberToSplit\>)**  
  
**Description**  

Splits \<sSobGroupToSplit\> into max(\<iNumberToSplit\>, SobGroup\_Count(\<sSobGroupToSplit\>)) individual sobgroups.  
Returns the number of sobgroups created, which can then be accessed via "sSobGroupOut"..0, "sSobGroupOut"..1, ... "sSobGroupOut"..[ReturnedValue](http://wiki.hw2.info/ReturnedValue/edit "Create this page")

  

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

  - [Apollyon470](Apollyon470.html)

  
**Related Pages:**  

[UserFunctionReference](UserFunctionReference.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/UserFunctionSobGroup_SplitGroup?show_comments=0)\]

I don't understand the description.

\-- [MiKail](MiKail.html) (2004-02-22 16:45:32)

Why not return the names of the created groups too? Lua supports multiple return values from a function.

\-- [ThoughtProcess](ThoughtProcess.html) (2004-02-25 16:54:35)

"Why not return the names of the created groups too?"\<br /\>  
I assume because he used it in "while loops" to control individual ships.\<br /\>  
\<br /\>  
"I don't understand the description."\<br /\>  
It splits a [SobGroup](SobGroup.html) into individual [SobGroups](http://wiki.hw2.info/SobGroups/edit "Create this page"). So 5 ships in [SobGroupA](http://wiki.hw2.info/SobGroupA/edit "Create this page") become [SobGroupB0](http://wiki.hw2.info/SobGroupB0/edit "Create this page") to [SobGroupB4](http://wiki.hw2.info/SobGroupB4/edit "Create this page"). Thus allowing you to do ..whatever.. to the ships individually, instead of as a group. The function also returns the number of the split [SobGroups](http://wiki.hw2.info/SobGroups/edit "Create this page") it created to whatever process called it.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-06-08 14:12:12)

Thanks for the info\!

\-- [MiKail](MiKail.html) (2006-07-03 01:26:17)

[Page History](http://wiki.hw2.info/UserFunctionSobGroup_SplitGroup/history "Click to view recent edits to this page") :: [2006-09-01 13:21:11](http://wiki.hw2.info/UserFunctionSobGroup_SplitGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionSobGroup_SplitGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1933 seconds
