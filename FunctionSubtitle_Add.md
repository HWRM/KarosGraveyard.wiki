Homeworld 2 : [FunctionSubtitle\_Add](FunctionSubtitle_Add.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Subtitle\_Add(\<iActor\>, \<sText\>, \<fTime\>)**  
  
**Description**  

Displays at the left top of the screen an actor's image along with the specified text or pre-defined string. See [HW2\_SubTitleEvent](FunctionHW2_SubTitleEvent.html) for an equivalent function to be called from within an event table.

  
**Example**  

`Subtitle_Add(Actor_FleetIntel, "This is Fleet Intel", 5)`  
`Subtitle_Add(Actor_FleetIntel, "$4520", 5)`

  
**Arguments**  

**\<iActor\>:** the index number of the actor; it corresponds to iThemeNumber in [addTheme](FunctionaddTheme.html).  
Note: you can use the following variables in place of the actor's index number:  

Actor\_LocationCard  
Actor\_Talorn  
Actor\_AllShips3  
Actor\_AllShips2  
Actor\_AllShips  
Actor\_Bentusi  
Actor\_Chimera  
Actor\_Keeper  
Actor\_Makaan  
Actor\_FleetCommand  
Actor\_FleetIntel  

**\<sText\>:** the text you want to be displayed; it can be a quoted string or the index of a localised string.  
**\<fTime\>:** the time in seconds that the subtitle should remain on the screen.

  
**Scope**  

  - [Gamerule](ScopeGameType.html)

  
**Related Pages:**  

[addTheme](FunctionaddTheme.html)

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSubtitle_Add?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSubtitle_Add/history "Click to view recent edits to this page") :: [2006-08-30 15:26:03](http://wiki.hw2.info/FunctionSubtitle_Add/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSubtitle_Add/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0858 seconds
