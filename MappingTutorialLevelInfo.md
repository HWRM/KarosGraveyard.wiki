Homeworld 2 : [MappingTutorialLevelInfo](MappingTutorialLevelInfo.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Go Back to [MappingTutorial](MappingTutorial.html)**  
  
**1. Creating the Map Directory**  
  

Create a series of directories in your "[Homeworld2](Homeworld2.html)\\Data\\" folder, called "Data\\LevelData\\multiplayer\\deathmatch\\". This is where you should store all custom maps, since this is where HW2 will be looking for them.

  
  
**2. Creating a �.level� File**  
  

Open up [WordPad](WordPad.html). Save a new file as �**\<xxx\>.level**� where **\<xxx\>** is whatever you like.  
Tip: have Windows always open .level files in [WordPad](WordPad.html).  
Tip: don�t name it "Test.level". HW2 does not like this for some reason.

  
  
**3. Adding In-Game Level Information**  
  

This is stuff that will show up in multiplayer menus in-game. Add in this text:

  

**`levelDesc = "xxx"; maxPlayers = y;`**

  

Whatever you type instead of xxx will be the **level name** that is shown in-game.  
The value you type in for y will be the **number of players** required to play the level.  
Tip: while still testing the level, you should set the name to �A� so that it will be selected by default when you start a CPU skirmish (provided it�s a 2-player map, at any rate).

  
  
**4. Adding Player Information**  
  

Add in this text:

  

**` player = {}  `**

player\[0\] =  
{  

id = 0,  
name = "Vaygr",  
resources = 1500,  
raceID = 2,  
startPos = 1,  

}  
player\[1\] =  
{  

id = 1,  
name = "Hiigaran",  
resources = 1500,  
raceID = 1,  
startPos = 1,  

}

  

If you want to have more than two players, just add extra players, and remember: **id** should always start at zero and increase by one for each additional player. **startPos** should always equal 1. **raceID** should oscillate between 1 and 2 (or more, if there are any additional races) like you see above. The other values should be mostly left alone, as they are handled by in-game selections.  
Tip: to add comments in your ".level" file, simply precede a line with two hypens: --

  

There are 3 comments on this page. \[[Display comments](http://wiki.hw2.info/MappingTutorialLevelInfo?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/MappingTutorialLevelInfo/history "Click to view recent edits to this page") :: [2006-11-07 16:01:22](http://wiki.hw2.info/MappingTutorialLevelInfo/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/MappingTutorialLevelInfo/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0881 seconds
