Homeworld 2 : [TutorialNewUIScreen](TutorialNewUIScreen.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Create a New UI Screen and Main Menu Item** by Mikail  
  
**Step One**  

  - Copy "PlayMoviesScreen.lua". You can find it in "...\\data\\ui\\NewUI".
  - Rename the copied file to "MyNewScreen.lua" and paste it into the same directory.

  
  
**Step Two**  

  - Open up "UISettings.lua". You can find it in "...\\data\\ui\\NewUI".
  - Duplicate the table entry belonging to "PlayMoviesScreen".
  - Change the value of the duplicated **name** variable, from:  
    `"PlayMoviesScreen"`

  

to:  

`"MyNewScreen"`

  

Change the value of the duplicated **filename** variable, from:  

`"DATA:\\UI\\""NewUI""\\""PlayMoviesScreen.lua"##      to:         ##"DATA:\\UI\\NewUI\\MyNewScreen.lua"##      - Delete the duplicated line that says:         ##type = "PlayMoviesScreen",##   **__Step Three__**     - Open up "NewMainMenu.lua". You can find it in "...\data\ui\NewUI\Main\New".     - Duplicate the table entry belonging to "PlayMoviesScreen".     - Change the value of the duplicated **text** variable,     from:         ##"$2608"##      to:         ##"MyNewScreen"##      - Change the value of the duplicated **onMouseClicked** variable,     from:         ##"UI_ShowScreen(\"PlayMoviesScreen\", eTransition)"##      to:         ##"UI_ShowScreen(\"MyNewScreen\", eTransition)"##      - Delete the duplicated line that says:         ##name = "btnMovies",##   **__Step Four__**     Make any changes you feel are necessary to "MyNewScreen.lua""".  Discussion:`

  - [Tutorial: Creating a New UI Screen and Menu Item](http://forums.relicnews.com/showthread.php?s=&threadid=24345)![http://forums.relicnews.com/showthread.php?s=\&threadid=24345](http://wiki.hw2.info/images/url.png)

  
**Related Pages:**  

[Tutorials](Tutorials.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/TutorialNewUIScreen?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialNewUIScreen/history "Click to view recent edits to this page") :: [2004-04-27 07:36:50](http://wiki.hw2.info/TutorialNewUIScreen/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialNewUIScreen/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0755 seconds
