Homeworld 2 : [TutorialNewMissileType](TutorialNewMissileType.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Create a New Missile Type** by [Ranger](RangerHW.html).  
  
The following tutorial describes how to create a new missile type using an existing missile type as a template.  
This tutorial also assumes that you have the [undumped](DefinitionUndump.html) Lua files unzipped into your game's "Data" directory and that you have a basic understanding of Microsoft Windows operations.  
  
From this point on the template missile will be referred to as **\<template\_missile\>**, and the new missile will be referred to as **\<new\_missile\>**. Replace these names with the appropriate missile names (e.g., `hgn_longrangetorpedo` for the template missile, and `rng_phoenix2missile` for the new missile).  
  

1.  Using Spooky's [Relic Archive Tool](UtilityBIG.html), extract the ".hod" file for **\<template\_missile\>** from the "homeworld2.big" file. The ".hod" file will automatically be placed in the game's "Data\\missile\\**\<template\_missile\>**" directory.
2.  Go to the game's "Data\\missile" directory.
3.  Copy and paste the "**\<template\_missile\>**" directory to your desktop. Rename the copy to "**\<new\_missile\>**".
4.  Go to the "**\<new\_missile\>**" directory.
5.  Rename the "**\<template\_missile\>**.events", "**\<template\_missile\>**.miss" and "**\<template\_missile\>**.hod" files to "**\<new\_missile\>**.events", "**\<new\_missile\>**.miss" and "**\<new\_missile\>**.hod", respectively.
6.  Go to the game's "Data\\scripts\\weaponfire" directory.
7.  Copy and paste the "**\<template\_missile\>**" directory to your desktop. Rename the copy to "**\<new\_missile\>**".
8.  Go to the "**\<new\_missile\>**" directory.
9.  Rename "**\<template\_missile\>**.wf" file to "**\<new\_missile\>**.wf".
10. Make any desired modifications to the new missile's stats by modifying the corresponding ".events", ".miss", and ".wf" files. If you merely want an exact copy of **\<template\_missile\>**, you will not need to change anything.
11. Create a new weapon (".wepn") file -- or modify an existing one -- and have it use your new missile.  
    Note: see the [StartWeaponConfig](FunctionStartWeaponConfig.html) function for more information.  
12. Start the game and play a skirmish match to test your new missile.

  
Steps 10 and 11 are the only steps where you will need to edit the contents of any files (using a text editor, such as Notepad). All other steps merely require you to copy, paste, and rename directories and files.  
  
**Related Pages:**  

[StartWeaponConfig](FunctionStartWeaponConfig.html)

[Tutorials](Tutorials.html)

There are 2 comments on this page. \[[Display comments](http://wiki.hw2.info/TutorialNewMissileType?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialNewMissileType/history "Click to view recent edits to this page") :: [2006-01-26 21:50:01](http://wiki.hw2.info/TutorialNewMissileType/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialNewMissileType/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [RangerHW](RangerHW.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1032 seconds
