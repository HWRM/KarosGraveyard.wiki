Homeworld 2 : [UserFunctionPlayer\_Team](UserFunctionPlayer_Team.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

Returns the team number of a player (may be a different number than what is in the game-setup screen).  
  

\-------------------------------------------------------------------------------  
\-- returns the team number of a player (may be different than what is in the game-setup screen)  
\-- function created by Mikail  
\--  
function Player\_Team(iPlayer)  
    local TeamsTable = {}  
    for playerIndex = 0, PlayerCount do  
        local IsAllied = 0  
        for i = 1, getn(TeamsTable) do  
            if (AreAllied(playerIndex, TeamsTable\[i\]) == 1) then  
                IsAllied = 1  
                break  
            end  
        end  
        if (IsAllied == 0) then  
            tinsert(TeamsTable, playerIndex)  
        end  
    end  
    for i = 1, getn(TeamsTable) do  
        if (AreAllied(iPlayer, TeamsTable\[i\]) == 1) then  
            return i  
        end  
    end  
end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionPlayer_Team?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionPlayer_Team/history "Click to view recent edits to this page") :: [2006-09-01 13:22:47](http://wiki.hw2.info/UserFunctionPlayer_Team/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionPlayer_Team/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1001 seconds
