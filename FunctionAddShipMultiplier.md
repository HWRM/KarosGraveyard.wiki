Homeworld 2 : [FunctionAddShipMultiplier](FunctionAddShipMultiplier.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**[AddShipMultiplier](FunctionAddShipMultiplier.html)(\<rShip\>, \<sMultiplierType\>, \<sTarget\>, \<sScaleType\>, \<fMinMultiplier\>, \<fMaxMultiplier\>, \<fRadius\>)**  
**[AddSubSystemMultiplier](FunctionAddSubSystemMultiplier.html)(\<rSubSystem\>, \<sMultiplierType\>, \<sTarget\>, \<sScaleType\>, \<fMinMultiplier\>, \<fMaxMultiplier\>, \<fRadius\>)**  
  
**Description**  

These functions give a ship or subsystem the ability to increase or decrease the specified statistic of itself, or of all friendly ships including itself, other friendly ships excluding itself, or all enemies within the specified radius. The amount of increase or decrease depends on the specified multiplier, and the multiplier can vary depending on the current health of the ship or subsystem providing the multiplier.

  

[AddShipMultiplier](FunctionAddShipMultiplier.html) is called within a .ship file, while [AddSubSystemMultiplier](FunctionAddSubSystemMultiplier.html) is called within a .subs file.

  
**Example**  

`AddShipMultiplier(NewShipType, "WeaponAccuracy", "OwnShipsWithinRadiusExcludingThisShip", "Linear", 1.15, 1.15, 4500)`  
`AddSubSystemMultiplier(NewSubSystemType, "BuildSpeed", "ThisShipOnly", "Linear", 1.3, 1, 0)`

  
**Arguments**  

**\<rShip\>** and **\<rSubSystem\>**: Reference to the ship or subsystem. Generally, this will be `NewShipType` or `NewSubSystemType`, respectively.  
**\<sMultiplierType\>**: Specifies the statistic to be affected by the multiplier. See [Modifiable Values](ModifiableValues.html).  
**\<sTarget\>**: Specifies which ships within the fRadius receive the specified multiplier. Possible values are `EnemyShipsWithinRadius`, `OwnShipsWithinRadius`, `OwnShipsWithinRadiusExcludingThisShip`, and `ThisShipOnly`.  
**\<sScaleType\>**: Possible values are `Linear` and `None`. If set to `Linear`, the actual multiplier applied depends on the current health of the ship or subsystem providing the multiplier. If the ship or subsystem has 0 health, the fMinMultiplier is used. With any health greater than 0, the multiplier is scaled in a linear fashion up to the value of fMaxMultiplier if the ship or subsystem has full health. If set to `None`, the fMaxMultiplier value is always used for all affected ships.  
**\<fMinMultiplier\>**: The minimum possible multiplier if sScaleType is set to `Linear` and the ship or subsystem providing the multiplier has 0 health.  
**\<fMaxMultiplier\>**: The maximum possible multiplier if sScaleType is set to `Linear` and the ship or subsystem providing the multiplier has full health, or the multiplier if sScaleType is set to `None`.  
**\<fRadius\>**: The radius within which any ship allowed by the sTarget setting is affected by the specified multiplier type.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Modifiable Values](ModifiableValues.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionAddShipMultiplier?show_comments=0)\]

Thanks, Nickerson, for inputting the basic info.  
Reformated the entire page.  
Clarified and corrected descriptions.  
Fixed (many) typos.  
Added [AddSubSystemMultiplier](http://wiki.hw2.info/AddSubSystemMultiplier/edit "Create this page") function.

\-- [RangerHW](RangerHW.html) (2003-10-10 16:15:52)

Made it even more pretty. :)

\-- [ThoughtProcess](ThoughtProcess.html) (2003-10-10 19:04:55)

Cleaned up page slightly to make more standardized with other pages.

\-- [RangerHW](RangerHW.html) (2003-10-13 11:43:15)

Modified the order of arguments between min and max values; max comes first.

\-- [SunTzu](SunTzu.html) (2006-03-11 15:13:29)

forget about that, I got confused :(

\-- [SunTzu](SunTzu.html) (2006-03-12 06:18:26)

[Page History](http://wiki.hw2.info/FunctionAddShipMultiplier/history "Click to view recent edits to this page") :: [2006-03-12 06:17:26](http://wiki.hw2.info/FunctionAddShipMultiplier/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionAddShipMultiplier/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [NickersonM](NickersonM.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1711 seconds
