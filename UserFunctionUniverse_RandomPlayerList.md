Homeworld 2 : [UserFunctionUniverse\_RandomPlayerList](UserFunctionUniverse_RandomPlayerList.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Universe\_RandomPlayerList()**  
  
**Description**  

Returns a randomized list of player indices as the contents of a table.

  
**Example**  

`local playerList = Universe_RandomPlayerList() for i, playerIndex in playerList do`

...code...  

end

  
**Arguments**  

None.

  
**Definition**  

function Universe\_RandomPlayerList()  
    local PlayerCount = Universe\_PlayerCount()  
    local PlayerTable = {}  
    local PlayerIndex = 1  
    while (getn(PlayerTable) \< PlayerCount) do  
        local PlayerRandom = random(0, PlayerCount - 1)  
        local PlayerAlready = 0  
        for i, k in PlayerTable do  
            if (k == PlayerRandom) then  
                PlayerAlready = 1  
                break  
            end  
        end  
        if (PlayerAlready == 0) then  
            PlayerTable\[PlayerIndex\] = PlayerRandom  
            PlayerIndex = PlayerIndex + 1  
        end  
    end  
    return PlayerTable  
end

  
**Related Pages:**  

[User-Function Reference](UserFunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionUniverse_RandomPlayerList?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionUniverse_RandomPlayerList/history "Click to view recent edits to this page") :: [2006-09-01 13:23:54](http://wiki.hw2.info/UserFunctionUniverse_RandomPlayerList/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionUniverse_RandomPlayerList/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1114 seconds
