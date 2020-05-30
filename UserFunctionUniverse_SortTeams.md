Homeworld 2 : [UserFunctionUniverse\_SortTeams](UserFunctionUniverse_SortTeams.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Description**  
  
Sorts the list of players into teams, and stores the result in a table.  
Note that two global variables must be declared before calling this function: a table named "aTeam", and an integer named "nTeam".  
  

function Universe\_SortTeams()  
    -- reset the team array  
    aTeam = {}  
    -- for every player...  
    for playerIndex = 0, (Universe\_PlayerCount() - 1) do  
        local iTeam2 = 0  
        local bAlly = 0  
        -- sort players into teams  
        for i = 1, getn(aTeam) do  
            for j = 1, getn(aTeam\[i\]) do  
                if (AreAllied(aTeam\[i\]\[j\], playerIndex) == 1) then  
                    tinsert(aTeam\[i\], playerIndex)  
                    iTeam2 = i  
                    bAlly = 1  
                    break  
                end  
            end  
        end  
        if (bAlly == 0) then  
            tinsert(aTeam, {playerIndex,})  
            iTeam2 = getn(aTeam)  
        end  
    end  
    -- count the number of teams  
    nTeam = getn(aTeam)  
end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionUniverse_SortTeams?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionUniverse_SortTeams/history "Click to view recent edits to this page") :: [2006-09-01 13:24:41](http://wiki.hw2.info/UserFunctionUniverse_SortTeams/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionUniverse_SortTeams/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1028 seconds
