Homeworld 2 : [FunctionStartShipHardPointConfig](FunctionStartShipHardPointConfig.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**[StartShipHardPointConfig](http://wiki.hw2.info/StartShipHardPointConfig/edit "Create this page")(\<rObject\>, \<sHardpointName\>, \<sJointName\>, \<sHardpointType\>, \<sHardpointFamilyName\>, \<sHealthType\>, \<sDefaultSubsystem\>, \<sFittingSubsystem1\>, \<sFittingSubsystem2\>, \<sFittingSubsystem3\>, \<sFittingSubsystem4\>, \<sFittingSubsystem5\>, \<sFittingSubsystem6\>, \<sFittingSubsystem7\>, \<sFittingSubsystem8\>)**  
  
**Description**  

Defines a hardpoint that can contain a subsystem such as a production facility, a subsystems module (eg. platform control, research module), a sensor system or a buildable weapon.  
Note: it is recommended that the hardpoint is one that exists on the HOD file.  
Note: See this [discussion](http://forums.relicnews.com/showthread.php?s=&threadid=23059)![http://forums.relicnews.com/showthread.php?s=\&threadid=23059](http://wiki.hw2.info/images/url.png) on invisible hardpoints.  
Note: See this [discussion](http://forums.relicnews.com/showthread.php?t=57202)![http://forums.relicnews.com/showthread.php?t=57202](http://wiki.hw2.info/images/url.png) on innate and indestructible hardpoints.

  
**Example**  

`StartShipHardPointConfig(NewShipType, "Production 1", "HardPoint_Production1", "System", "Production", "Destroyable", "", "Vgr_C_Production_Fighter", "Vgr_C_Production_Corvette", "Vgr_C_Production_Frigate", "", "", "", "", "")`  
Note: the above example defines a hardpoint on a Vaygr carrier, able to build one of the three production facilities.

  
**Arguments**  

**\<rObject\>:** A reference to the type of object. Should generally be [NewShipType](NewShipType.html).  
**\<sHardPointName\>:** the name of the hardpoint.  
**\<sJointName\>:** the name of the joint in Maya.  
**\<sHardPointType\>:** the type of hardpoint. Can be "Weapon", "Production" or "System".  
**\<sHardpointFamilyName\>:** the name of the family this harpoint belongs to. Can be "Production", "Innate", "Sensors" or "Generic".  
**\<sHealthType\>:** determines the effect that damage has upon this subsystem. Can be "Indestructible", "Damagable" or "Destroyable".  
**\<sDefaultSubsystem\>:** the name of the subsystem that appears here by default (e.g. when the ship is built).  
**\<sFittingSubsystem1\>** to **\<sFittingSubsystem8\>**: the names of the subsystems that can be built on this hardpoint.

  
**Related Pages:**  

[Discussion](http://forums.relicnews.com/showthread.php?t=23059)![http://forums.relicnews.com/showthread.php?t=23059](http://wiki.hw2.info/images/url.png)

[Discussion](http://forums.relicnews.com/showthread.php?t=57202)![http://forums.relicnews.com/showthread.php?t=57202](http://wiki.hw2.info/images/url.png)

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionStartShipHardPointConfig?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionStartShipHardPointConfig/history "Click to view recent edits to this page") :: [2005-07-12 20:03:56](http://wiki.hw2.info/FunctionStartShipHardPointConfig/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionStartShipHardPointConfig/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [VarisWiki](VarisWiki.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0638 seconds
