Homeworld 2 : [UserFunctionPlayer\_NumberOfShips](UserFunctionPlayer_NumberOfShips.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

\-------------------------------------------------------------------------------  
\-- counts the total number of ships in a player's fleet  
\--  
function Player\_NumberOfShips(iPlayer)  
    local iRace = Player\_GetRace(iPlayer) + 1  
    local ShipCount = 0  
    dofilepath(\[\[data:scripts/race.lua\]\])  
    dofilepath(\[\[data:scripts/building and research/\]\] .. races\[iRace\]\[1\] .. \[\[/build.lua\]\])  
    for i, iCount in build do  
        if (iCount.Type \~= 1) then  
            ShipCount = ShipCount + Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping(iPlayer, iCount.ThingToBuild)  
        end  
    end  
    return ShipCount  
end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionPlayer_NumberOfShips?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionPlayer_NumberOfShips/history "Click to view recent edits to this page") :: [2006-09-01 13:25:44](http://wiki.hw2.info/UserFunctionPlayer_NumberOfShips/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionPlayer_NumberOfShips/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1036 seconds
