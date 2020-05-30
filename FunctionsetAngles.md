Homeworld 2 : [FunctionsetAngles](FunctionsetAngles.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setAngles(\<vObjectType\>, \<fTriggerHappy\>, \<fMinAzimuth\>, \<fMaxAzimuth\>, \<fMinDeclination\>, \<fMaxDeclination\>)**  
  
**Description**  

This function determines the cone of fire of a weapon, as well as the range of movement of a turret.  
This function must be called from within a ".wepn" file.

  
**Example**  

`setAngles(NewWeaponType, 0, -180, 180, -5, 60)`

  
**Arguments**  

1.  **\<vObjectType\>**: Reference to the weapon. This should always be `NewWeaponType`.
2.  **\<fTriggerHappy\>**: Specifies the cone of fire of the weapon in any direction from center. The actual coverage is twice this value. For example, with a value of `10`, the weapon can cover 10 degrees up, 10 degrees down, 10 degrees left, and 10 degrees right, plus all of the area in between. Thus, the weapon will actually have a firing cone of 20 degrees. A weapon of type "Gimble" can aim and fire at any targets within this cone. A weapon of type "Fixed" or "AnimatedTurret" can fire if any targets are within this cone, but the weapon will not actually aim at the target. However, a turreted weapon will attempt to aim at the target by moving its turret. See the [StartWeaponConfig](FunctionStartWeaponConfig.html) function for information on weapon types.
3.  **\<fMinAzimuth\>**: Specifies the minimum azimuth (horizontal tracking) of a turret, in degrees. That is, how far a turret may rotate counterclockwise. This is in relation to the turret's orientation. A turret mounted on the bottom of a ship uses this value to rotate clockwise when viewing the ship from above.
4.  **\<fMaxAzimuth\>**: Specifies the maximum azimuth (horizontal tracking) of a turret, in degrees. That is, how far a turret may rotate clockwise. This is in relation to the turret's orientation. (See **\<fMinAzimuth\>**.)
5.  **\<fMinDeclination\>**: Specifies the minimum declination (vertical tracking) of a turret, in degrees. That is, how far a turret's barrels may swivel down. This is in relation to the turret's orientation. This value determines how far a turret may aim up if the turret is mounted on on the bottom of a ship, and how far it may aim right if mounted vertically on the left side.
6.  **\<fMaxDeclination\>**: Specifies the maximum declination (vertical tracking) of a turret, in degrees. That is, how far a turret's barrels may swivel up. This is in relation to the turret's orientation. (See **\<fMinDeclination\>**.)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Object Scope](ScopeObject.html)

[StartShipWeaponConfig](FunctionStartShipWeaponConfig.html)

[StartWeaponConfig](FunctionStartWeaponConfig.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionsetAngles?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionsetAngles/history "Click to view recent edits to this page") :: [2007-08-19 14:10:43](http://wiki.hw2.info/FunctionsetAngles/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetAngles/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [RangerHW](RangerHW.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0918 seconds
