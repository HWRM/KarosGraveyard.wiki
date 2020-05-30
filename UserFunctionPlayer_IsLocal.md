Homeworld 2 : [UserFunctionPlayer\_IsLocal](UserFunctionPlayer_IsLocal.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Player\_IsLocal()**  
  
**Description**  

Returns true if the player is the local player.

  
**Example**  

`if (Player_IsLocal(iPlayer) == 1) then`  

`Subtitle_Message("Display this text.", 30)`  

`end`

  
**Arguments**  

**\<iPlayer\>**: the index number of the player.

  
**Definition**  

\-------------------------------------------------------------------------------  
\-- Returns true if the player is the local player.  
\--  
function Player\_IsLocal(iPlayer)  
    if (iPlayer == FE\_GetCurrentPlayerIndex()) then  
        return 1  
    else  
        return 0  
    end  
end

  
**Related Pages**  

[User-Function Reference](UserFunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionPlayer_IsLocal?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionPlayer_IsLocal/history "Click to view recent edits to this page") :: [2006-09-01 13:24:14](http://wiki.hw2.info/UserFunctionPlayer_IsLocal/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionPlayer_IsLocal/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0932 seconds
