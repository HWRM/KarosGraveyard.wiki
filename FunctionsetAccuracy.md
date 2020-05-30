Homeworld 2 : [FunctionsetAccuracy](FunctionsetAccuracy.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setAccuracy(\<vObjectType\>, \<bEnable\>, {\<vFamilyName1\> = \<fValue1\>,}, {\<vFamilyName2\> = \<fValue2\>,}, ... , {\<vFamilyNameN\> = \<fValueN\>,},)**  
  
**Description**  
  
  
**Example** *(from "hgn\_pulsar.wepn")*  

`setAccuracy(NewWeaponType, 1, {Fighter = 0.25,}, {Corvette = 0.4,}, {munition = 0.2,}, {Frigate = 0.6, damage = 1,}, {SmallCapitalShip = 0.6, damage = 1,}, {BigCapitalShip = 0.6, damage = 1,}, {ResourceLarge = 0.6, damage = 1,})`

  
**Arguments**  

**\<vObjectType\>**: should always be `NewWeaponType`.  
**\<bEnable\>**: enables/disables the ability. 0 means that the ability is added by something else, while 1 means that the ship has that ability from the beginning.  
**\<vFamilyName1\>** to **\<vFamilyNameN\>**: the name of a family.  
**\<fValue1\>** to **\<fValueN\>**: the accuracy multiplier versus the named family. Must be between 0 and 1.

  
**Scope:**  

  - [Object Scope](ScopeObject.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionsetAccuracy?show_comments=0)\]

Does it matter how many families are passed to the function as arguments?

\-- [MiKail](MiKail.html) (2005-07-10 23:24:44)

Isn't \<bEnable\> actually the default accuracy setting for all Families? The vFamilyName & fValue are then used to override the default setting.

\-- [GreyGhost](http://wiki.hw2.info/GreyGhost/edit "Create this page") (2006-12-06 05:11:50)

quite right,\<bEnable\> actually the default accuracy setting for all Families

\-- [TryanZhu](http://wiki.hw2.info/TryanZhu/edit "Create this page") (2007-08-23 02:06:05)

[Page History](http://wiki.hw2.info/FunctionsetAccuracy/history "Click to view recent edits to this page") :: [2006-11-06 10:33:03](http://wiki.hw2.info/FunctionsetAccuracy/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetAccuracy/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MultiPlicity](MultiPlicity.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1022 seconds
