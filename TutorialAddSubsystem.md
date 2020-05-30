Homeworld 2 : [TutorialAddSubsystem](TutorialAddSubsystem.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Add a Subsystem to a Ship**  
  
Note: I patched this stuff together from what was in the FAQ. I didn't check for mistakes. Please fix anything that's wrong, or make additions. -Mikail  
  
As an example let's look at the hyperspace module on the carrier. Look for this line (in the corresponding ".ship" file):  
  

`AddShipAbility(NewShipType, "HyperSpaceCommand", 0, ...)`

  
and change the "0" to a "1". The 0 means that the ability is added by something else, while a 1 means that the ship has that ability from the beginning.  
  
You also want to look for something like this:  
  

`StartShipHardPointConfig(NewShipType,"Generic 1", "HardpointGeneric1", "System", "Generic", "Destroyable", "", "Hgn_C_Module_Research", "Hgn_C_Module_Hyperspace", "Hgn_C_Module_PlatformControl","Hgn_C_Module_CloakGenerator", "Hgn_C_Module_HyperspaceInhibitor", "Hgn_C_Module_FireControl", "Hgn_C_Module_ResearchAdvanced", "Hgn_C_Module_BuildSpeed")`

  
and change "\<modulename\>" to the name of the subsystem you want to be there when the ship is built (e.g. "Hgn\_C\_Module\_Hyperspace").  
  
**Related Pages**  

[Tutorials](Tutorials.html)

<http://forums.relicnews.com/showthread.php?s=&threadid=21842>![http://forums.relicnews.com/showthread.php?s=\&threadid=21842](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/TutorialAddSubsystem?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialAddSubsystem/history "Click to view recent edits to this page") :: [2007-08-21 00:58:51](http://wiki.hw2.info/TutorialAddSubsystem/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialAddSubsystem/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0885 seconds
