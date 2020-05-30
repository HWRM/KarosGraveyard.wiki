Homeworld 2 : [UserFunctionPlayer\_BequeathRUs](UserFunctionPlayer_BequeathRUs.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Description**  
Transfers all of Player 1's RUs to Player 2.  
  

Player\_BequeathRUs(iPlayer1, iPlayer2)  
    local Player1RU = Player\_GetRU(iPlayer1)  
    local Player2RU = Player\_GetRU(iPlayer2)  
    Player\_SetRU(iPlayer2, Player1RU + Player2RU)  
    Player\_SetRU(iPlayer1, 0)  
end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionPlayer_BequeathRUs?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionPlayer_BequeathRUs/history "Click to view recent edits to this page") :: [2006-09-09 21:15:17](http://wiki.hw2.info/UserFunctionPlayer_BequeathRUs/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionPlayer_BequeathRUs/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0902 seconds
