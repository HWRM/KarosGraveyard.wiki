Homeworld 2 : [UserFunctionupdateTimer](UserFunctionupdateTimer.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**updateTimer()**  
  
**Description**  

Adds a timer to the top-left portion of the screen showing the amount of time that has elapsed since the start of the game.

  
**Example**  

`Rule_AddInterval("updateTimer", 1)`

  
**Arguments**  

  - None.

  
**Definition**  

    function updateTimer()
        dr_clear("timer")
        dr_setautoclear("timer",0)
        local time = Universe_GameTime();
        local h = floor(time/3600.0);
        local m = floor(time/60.0 - h*60);
        local s = time - m*60 - h*3600;
        local str = format("Time: %2.0fh %2.0fm %3.1fs",h, m, s)
        dr_text2d("timer",0.0,0.98,str, 255,255,255)
    end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionupdateTimer?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionupdateTimer/history "Click to view recent edits to this page") :: [2007-03-18 17:05:39](http://wiki.hw2.info/UserFunctionupdateTimer/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionupdateTimer/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0814 seconds
