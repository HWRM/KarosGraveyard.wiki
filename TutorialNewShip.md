Homeworld 2 : [TutorialNewShip](TutorialNewShip.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Create a New Ship** by Hiigaran|SF ([BlueTech](BlueTech.html) on Relic Forums)  
  
This tutorial shows how to create a completely new ship, instead of replacing an existing one. For this tutorial, we will be making a new scout, called the "Super Scout". The Super Scout will not have any new abilities, but they can be added later.  
  
**1. Create the new ship**  
  

First download LeftHandBlack's [Data.zip](ArchiveDataZip.html) and extract it to a folder on the desktop. If you do not have a [.BIG extractor](UtilityBIG.html), get one, and extract ship\\hgn\_scout\\hgn\_scout.hod to the data\\ship\\hgn\_scout folder on your desktop. Then open up data\\ship and find the folder named hgn\_scout. Copy this folder and rename the new one to be hgn\_superscout. Then open the new folder and rename all the files from hgn\_scout to hgn\_superscout. Make sure that the files and the folder name are **exactly** the same. Now open up hgn\_superscout.ship in Notepad or Textpad (**not** Wordpad) and change the line `NewShipType.displayedName = "$1500"` to `NewShipType.displayedName = "Super Scout"`. This is the name of the ship that will appear in the game.

  
  
**2. Add the ship to the Build Manager**  
  

Navigate back to data and open up scripts\\building and research\\hiigaran. Open build.lua. scroll down to the bottom and add the following before the last `}`.  
Note: if you don't add the ship to the build manager, the production modules will not work if it is a production ship. - Mikail

  

`{`

Type = Ship,  
ThingToBuild = "Hgn\_SuperScout",  
RequiredResearch = "",  
RequiredShipSubSystems = "",  
DisplayPriority = 11,  
DisplayedName = "Super Scout",  
Description = "\<b\>Description:\</b\> Normal scout copied for a tutorial. \\n\\n\<b\>Prerequisites:\</b\> None.",  

},

  
  
**3. Fix the Display Icon**  
  

If you put this into the game right now, the display icon in the build manager and the taskbar would be some derilect. To fix this, open up ship\\icons\\shipicons.lua. Scroll down to the bottom and add `Hgn_SuperScout = Hgn_Scout`.

  
  
**4. Put it all in the game**  
  

If you have not already done so, create a new shortcut to Homeworld 2 on your desktop. Right-click on it and click Properties. In the target line, add `-overrideBigfile`. Now copy all the contents of data (the one on your desktop) to homeworld2\\data. Now double-click on the new Homeworld 2 shortcut. There will be a new fighter in the build manager called Super Scout.

  
  
**Discussion:**  

  - [adding ships to hw2 (basic walkthrough)](http://forums.relicnews.com/showthread.php?s=&threadid=18466)![http://forums.relicnews.com/showthread.php?s=\&threadid=18466](http://wiki.hw2.info/images/url.png)

  
**Related Pages:**  

[Tutorials](Tutorials.html)

There are 6 comments on this page. \[[Display comments](http://wiki.hw2.info/TutorialNewShip?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialNewShip/history "Click to view recent edits to this page") :: [2004-01-28 19:53:22](http://wiki.hw2.info/TutorialNewShip/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialNewShip/revisions.xml "Click to view recent page revisions in XML format.") :: Nobody :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0974 seconds
