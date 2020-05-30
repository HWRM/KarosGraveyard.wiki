Homeworld 2 : [UserFunctionPlayer\_BequeathResearch](UserFunctionPlayer_BequeathResearch.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Description**  
Transfers all of [Player1](http://wiki.hw2.info/Player1/edit "Create this page")'s completed research to [Player2](http://wiki.hw2.info/Player2/edit "Create this page").  
  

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

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionPlayer_BequeathResearch?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionPlayer_BequeathResearch/history "Click to view recent edits to this page") :: [2006-09-01 13:25:14](http://wiki.hw2.info/UserFunctionPlayer_BequeathResearch/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionPlayer_BequeathResearch/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1306 seconds
