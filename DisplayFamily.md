Homeworld 2 : [DisplayFamily](DisplayFamily.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

[DisplayFamily](DisplayFamily.html) is a grouping system that organizes the build and research menus. Defined in Data\\scripts\\familylist.lua. For example, the corvette family reads thus:  
`  `

{  

name = "Corvette",  
stringParam = "$2101",  
numParam = 2,  

},

  
  
And in the ship definition file Vgr\_lasercorvette.ship we have the line:  
`  NewShipType.DisplayFamily = "Corvette" `  
  
In Data\\ui\\newui\\build\\finalbuild.lua it is written:  
  
`  `

{  

type = "[RadioButton](http://wiki.hw2.info/RadioButton/edit "Create this page")",  
buttonStyle = "[IGButtonCorvette](http://wiki.hw2.info/IGButtonCorvette/edit "Create this page")",  
name = "Corvette",  
helpTip = "$2624",  
helpTipTextLabel = "lblCurrentFacility",  
hotKeyID = 91,  

},

  
  
This means that there is a [DisplayFamily](DisplayFamily.html) Corvette defined, the Vgr\_lasercorvette ship is a member of this said family, and the family has its own button under the build menus. In other words, entries related to the Vaygr Laser corvettte appear under Corvette in the build menus.  
  
Note that [DisplayFamily](DisplayFamily.html) is not tightly connected to [BuildFamily](http://wiki.hw2.info/BuildFamily/edit "Create this page"), so you can do interesting things like mix different families and make new submenus for research and build. You can easily add your own [DisplayFamily](DisplayFamily.html) into familylist.lua.  
  
\--[VarisWiki](VarisWiki.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/DisplayFamily?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/DisplayFamily/history "Click to view recent edits to this page") :: [2004-01-14 13:38:48](http://wiki.hw2.info/DisplayFamily/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/DisplayFamily/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [VarisWiki](VarisWiki.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0579 seconds
