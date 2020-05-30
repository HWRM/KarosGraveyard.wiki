Homeworld 2 : [FunctionsetPenetration](FunctionsetPenetration.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setPenetration(, , , { = ,}, { = ,}, ..., { = ,})**  
  
**Description**  

This function is called within a ".wepn" file, and is used to determine a weapon's penetration against shields and armor families. You may specify an armor penetration exception for one or more armor families, if desired. Any family without an exception uses the default penetration.

  
**Example**  

`setPenetration(NewWeaponType, 5, 1, {ResArmour = 0.2,}, {PlanetKillerArmour = 0,}, {SubSystemArmour = 2.5,}, {TurretArmour = 0.55,})`

  
**Arguments**  

1.  **\<rWeapon\>:** Reference to the weapon. Generally, this will be `NewWeaponType`.
2.  **\<iFieldPenetration\>:** Percent chance of the weapon to penetrate a defense field. Possible values range from 0 to 100.
3.  **\<fDefaultPenetration\>:** Default penetration against any armor family for which an exception is not defined. The value is a multiplier to the weapon's damage. The weapon will not fire upon any target if set to 0, unless exceptions are defined.
4.  **\<sFamily1\>** to **\<sFamilyN\>**: Name of an armor family that has an exception to the default penetration value. One exception may be defined for each armor family. Possible values are the names of the armor families as defined in the familylist.lua file.
5.  **\<fPenetration1\>** to **\<fPenetrationN\>**: Penetration value for each corresponding armor family exception. (See **\<fDefaultPenetration\>**.)

  
**Related Pages:**  

[AddWeaponResult](FunctionAddWeaponResult.html)

[Function Reference](FunctionReference.html)

[StartShipWeaponConfig](FunctionStartShipWeaponConfig.html)

[StartWeaponConfig](FunctionStartWeaponConfig.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionsetPenetration?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionsetPenetration/history "Click to view recent edits to this page") :: [2006-01-20 14:06:27](http://wiki.hw2.info/FunctionsetPenetration/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetPenetration/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [RangerHW](RangerHW.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0846 seconds
