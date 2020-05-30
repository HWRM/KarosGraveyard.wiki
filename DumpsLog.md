Homeworld 2 : [DumpsLog](DumpsLog.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

This page lists the status of various files in regards to whether a successful dump was accomplished using them. Also listed is whether certian functions can be called from within them.  
  
It's important to know if the globals(), print(), and dofilepath() functions are accessible, since these functions can be used to glean information about a particular script's environment, or scope. I think that print() and dofilepath() are in the same library, so only one of them has to be checked for, and not both.  
  
Note that many LUA files have no (or almost no) scope -- they are simply storage for tables and variables. Sometimes, you can get around this if a table stores function calls in strings, which are executed later. This is the case among many of the UI LUAs, as well as the event tables in gametype LUAs.  
  

-----

  
data\\leveldata\\multiplayer\\deathmatch.lua *\[can dump\]*  

**did work**  
dofilepath  
globals  
**didn't work**  
The 'HW2\_' functions seem to only work in campaigns, for some reason.

  
\*.level *\[can't dump\]*  

**did work**  
dofilepath  
**didn't work**  
getn  
tinsert  
globals  
dostring

  
data\\ui\\newui\\main\\new\\newmainmenu.lua *\[can dump if quoted\]*  

**did work**  
dofilepath  
globals \[if quoted\]  
**didn't work**  
globals \[if unquoted\]

  
\*.resource, \*.ship, \*.missile, etc. *\[can dump\]*  

**did work**  
globals  
**didn't work**  
dofilepath

  
data\\art\\battlescar\\default.lua *\[can't dump\]*  

**did work**  
**didn't work**  
globals

  
data\\effect\\hyperspaceeffecttweaks.lua *\[can't dump\]*  

**did work**  
**didn't work**  
globals

  
music.lua  

**did work**  
**didn't work**  
dofilepath

  
bin\\driverConfig.lua *\[can't dump\]*  

**did work**  
**didn't work**  
globals

  
data\\scripts\\startingfleets\\vaygr00.lua *\[can't dump\]*  

**did work**  
dofilepath  
**didn't work**  
globals

  
data\\ai\\cpumilitary.lua *\[can dump\]*  

**did work**  
dofilepath  
globals  
**didn't work**

  
bin\\autoexec.lua *\[can dump\]*  

**did work**  
dofilepath  
globals  
**didn't work**

  
\*.madstate *\[can't dump\]*  

**did work**  
dofilepath  
**didn't work**  
globals

  
data\\scripts\\attack\\dogfight.lua *\[can't dump\]*  

**did work**  
dofilepath  
**didn't work**  
globals

  
\*.campaign *\[can't dump, no namespaces recognized\]*  

**did work**  
dofilepath  
**didn't work**  
globals

  
\*.events *\[can't dump\]*  

**did work**  
**didn't work**  
globals

  
data\\scripts\\debugfunctions.lua  

*not loaded by the game engine by default*

  
data\\scripts\\flightmaneuvers.lua *\[can't dump\]*  

**did work**  
**didn't work**  
globals

  
data\\scripts\\utilityfunctions.lua *\[can't dump\]*  

**did work**  
**didn't work**  
globals

  
bin\\profiles\\profile1\\playercfg.lua *\[can't dump, no namespaces recognized\]*  

**did work**  
dofilepath  
**didn't work**  
globals

  
data\\locale\\english\\scripts\\keybindings.lua *\[can't dump, even if quoted (curiously, no errors are produced if quoted)\]*  

**did work**  
dofilepath  
**didn't work**  
globals

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/DumpsLog?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/DumpsLog/history "Click to view recent edits to this page") :: [2006-01-19 19:07:20](http://wiki.hw2.info/DumpsLog/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/DumpsLog/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0796 seconds
