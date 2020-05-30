Homeworld 2 : [FunctionShowInfo](FunctionShowInfo.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**ShowInfo(\<iFlag\>)**  
  
**Description**  

Turns a debug display on. Mostly obsure data to the untrained eye, but it does show FPS. :)

  
**Example**  

In autoexec.lua, add the following:  
  

    function TurnInfoOn()
        ShowInfo(1)
        Rule_Remove("TurnInfoOn")
    end
    Rule_AddInterval("TurnInfoOn",5)

  
**Arguments**  

**\<iFlag\>**: 1 = Display on, 0 = Display off

  
**Notes**  

\- can only be used in the autoexec.lua

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionShowInfo?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionShowInfo/history "Click to view recent edits to this page") :: [2004-02-19 01:40:51](http://wiki.hw2.info/FunctionShowInfo/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionShowInfo/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [NickersonM](NickersonM.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0779 seconds
