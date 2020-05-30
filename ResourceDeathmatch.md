Homeworld 2 : [ResourceDeathmatch](ResourceDeathmatch.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

Here's a working, decompiled (and slightly edited) "Deathmatch.lua" for your reference, since the one decompiled from "[Homeworld2](Homeworld2.html).big" doesn't work.  
  

GUID =  
{ 110, 91, 157, 190, 18, 23, 250, 78, 144, 20, 41, 246, 181, 128, 214, 12, }  
GameRulesName = "$3203"  
Description = "$3230"  
  
GameSetupOptions =  
{  
    {  
        name = "resources",  
        locName = "$3240",  
        tooltip = "$3239",  
        default = 1,  
        visible = 1,  
        choices =  
        { "$3241", "0.5", "$3242", "1.0", "$3243", "2.0", },  
    },  
    {  
        name = "unitcaps",  
        locName = "$3214",  
        tooltip = "$3234",  
        default = 1,  
        visible = 1,  
        choices =  
        { "$3215", "Small", "$3216", "Normal", "$3217", "Large", },  
    },  
    {  
        name = "resstart",  
        locName = "$3205",  
        tooltip = "$3232",  
        default = 0,  
        visible = 1,  
        choices =  
        { "$3206", "1000", "$3207", "3000", "$3208", "10000", "$3209", "0", },  
    },  
    {  
        name = "lockteams",  
        locName = "$3220",  
        tooltip = "$3235",  
        default = 0,  
        visible = 1,  
        choices =  
        { "$3221", "yes", "$3222", "no", },  
    },  
    {  
        name = "startlocation",  
        locName = "$3225",  
        tooltip = "$3237",  
        default = 0,  
        visible = 1,  
        choices =  
        { "$3226", "random", "$3227", "fixed", },  
    },  
}  
  
dofilepath("data:scripts\\\\scar\\\\restrict.lua")  
  
function OnInit()  
    MPRestrict()  
    -- changed this from 'Rule\_Add' to 'RuleAdd\_Interval' to speed the game up -Mikail  
    Rule\_AddInterval("MainRule", 1)  
end  
  
  
\-------------------------------------------------------------------------------  
\-- main rule to call for this game type  
\--  
function MainRule()  
    local PlayerCount = Universe\_PlayerCount() - 1  
    local numAlive = 0  
    local numEnemies = 0  
    local gameOver = 1  
    -- check to see if ALL of our enemies are dead, then gameOver  
    for playerIndex = 0, PlayerCount do  
        if (Player\_IsAlive(playerIndex) == 1) then  
            -- kill the player if the player has no production capability  
            if (Player\_HasShipWithBuildQueue(playerIndex) == 0) then  
                Player\_Kill(playerIndex)  
            -- else, only process 'alive' players  
            else  
                -- compare this player against all others  
                for otherPlayerIndex = 0, PlayerCount do  
                    -- are enemies?  
                    if (AreAllied(playerIndex, otherPlayerIndex) == 0) then  
                        -- is the enemy alive - if so the game is still on  
                        if (Player\_IsAlive(otherPlayerIndex) == 1) then  
                            gameOver = 0  
                        else  
                            numEnemies = numEnemies + 1  
                        end  
                    end  
                end  
                numAlive = numAlive + 1  
            end  
        end  
    end  
    -- special case: if there are no enemies, then never end  
    if ((numEnemies == 0) and (numAlive \> 0)) then  
        gameOver = 0  
    end  
    -- if gameOver flag is still set then the game is OVER  
    if (gameOver == 1) then  
        Rule\_Add("waitForEnd")  
        Event\_Start("endGame")  
        Rule\_Remove("MainRule")  
    end  
end  
  
function waitForEnd()  
    if (Event\_IsDone("endGame")) then  
        setGameOver()  
        Rule\_Remove("waitForEnd")  
    end  
end  
  
\-- EVENTS Create the events table. The name of this table must always be 'Events' because this is what the game looks for.  
Events =  
{  
    endGame =  
    {  
        {  
            {"wID = Wait\_Start(5)", "Wait\_End(wID)"},  
        },  
    },  
}

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/ResourceDeathmatch?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/ResourceDeathmatch/history "Click to view recent edits to this page") :: [2006-09-08 12:09:09](http://wiki.hw2.info/ResourceDeathmatch/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/ResourceDeathmatch/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1624 seconds
