Homeworld 2 : [FunctionShowBackground](FunctionShowBackground.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**ShowBackground(\<iFlag\>)**  
  
**Description**  

Turns the background on and off.

  
**Example**  

In autoexec.lua, add the following:  
  

    function TurnBackGroundOff()
        ShowBackground(0)
        Rule_Remove("TurnBackgroundOff")
    end
    Rule_AddInterval("TurnBackgroundOff",5)

  
**Arguments**  

**\<iFlag\>**: 0 = background off, 1 = background on

  
**Notes**  

only works in autoexec.lua

There are 4 comments on this page. \[[Display comments](http://wiki.hw2.info/FunctionShowBackground?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionShowBackground/history "Click to view recent edits to this page") :: [2004-02-19 01:41:37](http://wiki.hw2.info/FunctionShowBackground/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionShowBackground/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [NickersonM](NickersonM.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0773 seconds
