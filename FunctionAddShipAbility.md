Homeworld 2 : [FunctionAddShipAbility](FunctionAddShipAbility.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**[AddShipAbility](AddShipAbility.html)(\<rShipTable\>, \<sString\>, \<iInteger\>, \<sString\>, \<bBool\>)**  
  
**Description**  

Quote from Mecha ([discussion thread](http://forums.relicnews.com/showthread.php?s=&threadid=18386)![http://forums.relicnews.com/showthread.php?s=\&threadid=18386](http://wiki.hw2.info/images/url.png)):  
"***AddShipAbility** is part of the modifier system, it says that this ship enables the defense field ability in other ships. You've set it to "ThisShipOnly" so it enables an already present defense field ability on the same ship. This is kind of pointless, just set the defense field ability to be active by default, no need for using the modifier system.*"

  

Used by eg. the cloaking and defense field abilities. Is this function required/obsolete? -[VarisWiki](VarisWiki.html)  
It works the same way as [AddSubSystemAbility](FunctionAddSubSystemAbility.html).

  
**Example**  

`AddShipAbility(NewShipType, "DefenseField", 1, "ThisShipOnly", 0)`

  
**Arguments**  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[AddSubSystemAbility](FunctionAddSubSystemAbility.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionAddShipAbility?show_comments=0)\]

It's not pointless. If I understand this correctly, this is kind of like the fire conrol module.

\-- [MiKail](MiKail.html) (2006-04-12 09:41:58)

I can't find the function anywhere in [ShipRuning](http://wiki.hw2.info/ShipRuning/edit "Create this page").xls. Where is it?

\-- [MiKail](MiKail.html) (2006-04-12 10:00:56)

ShipTuning.xls

\-- [MiKail](MiKail.html) (2006-04-12 10:01:11)

Look in the multipliers section.

\-- [SunTzu](SunTzu.html) (2006-04-13 09:42:35)

[Page History](http://wiki.hw2.info/FunctionAddShipAbility/history "Click to view recent edits to this page") :: [2006-08-28 10:05:32](http://wiki.hw2.info/FunctionAddShipAbility/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionAddShipAbility/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [VarisWiki](VarisWiki.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1026 seconds
