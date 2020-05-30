Homeworld 2 : [FunctionsetMissionComplete](FunctionsetMissionComplete.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setMissionComplete(\<bMissionComplete\>)**  
  
**Description**  

Ends the mission with either an "complete" or "incomplete" status.  
If the .campaign file associated with the gamerule uses the [postLevelComplete](FunctionpostLevelComplete.html) function, then the next mission will automatically begin if **\<bMissionComplete\>** is set to **1**.  
Note: this function can only be used inside singleplayer campaigns. Use [setGameOver](FunctionsetGameOver.html) to end the game in multiplayer/skirmish or stand-alone/tutorial missions. setGameOver also works in a campaign mission with a postLevelComplete function; it ends the game and starts the next mission. -[SunTzu](SunTzu.html)

  
**Example**  

`setMissionComplete(0)`

  
**Arguments**  

**\<bMissionComplete\>**: 0 = incomplete, 1 = complete.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[postLevelComplete](FunctionpostLevelComplete.html)

[setGameOver](FunctionsetGameOver.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionsetMissionComplete?show_comments=0)\]

Modified to explain how it works with psotlevelComplete

\-- [SunTzu](SunTzu.html) (2006-01-05 15:28:48)

Slight grammar fix.

\-- 0-3pool107-112.nas29.houston4.tx.us.da.qwest.net (2006-01-09 23:11:25)

[Page History](http://wiki.hw2.info/FunctionsetMissionComplete/history "Click to view recent edits to this page") :: [2006-01-15 07:46:01](http://wiki.hw2.info/FunctionsetMissionComplete/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetMissionComplete/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1038 seconds
