Homeworld 2 : [UserFunctionPlayer\_RestrictAllResearch](UserFunctionPlayer_RestrictAllResearch.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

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

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionPlayer_RestrictAllResearch?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionPlayer_RestrictAllResearch/history "Click to view recent edits to this page") :: [2006-09-01 13:25:30](http://wiki.hw2.info/UserFunctionPlayer_RestrictAllResearch/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionPlayer_RestrictAllResearch/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0957 seconds
