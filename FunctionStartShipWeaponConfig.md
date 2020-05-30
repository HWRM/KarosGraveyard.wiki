Homeworld 2 : [FunctionStartShipWeaponConfig](FunctionStartShipWeaponConfig.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**[StartShipWeaponConfig](FunctionStartShipWeaponConfig.html)(\<rShip\>, \<sWeapon\>, \<sHardpoint\>, \<sAnimation\>)**  
**[StartSubSystemWeaponConfig](FunctionStartSubSystemWeaponConfig.html)(\<rSubSystem\>, \<sWeapon\>, \<sHardpoint\>, \<sAnimation\>)**  
  
**Description**  

[StartShipWeaponConfig](FunctionStartShipWeaponConfig.html) is called within a .ship file, while [StartSubSystemWeaponConfig](FunctionStartSubSystemWeaponConfig.html) is called within a .subs file. These functions give a ship or subsystem a weapon, and are called once per weapon mounted on the ship, although turrets with two barrels must only call this function once despite the turret effectively having two weapons. A ship or subsystem may have more than one weapon fire from the same hardpoint and use the same or different animation. However, a ship or subsystem should not have more than one weapon mounted in the same turret, as each weapon will attempt to control the rotation and elevation of the turret separately, often preventing all weapons from firing in that turret. Only weapons of the type `Gimble` or `Fixed` can safely fire from the same hardpoint (see the [StartWeaponConfig](FunctionStartWeaponConfig.html) function).

  
**Example**  

`StartShipWeaponConfig(NewShipType, "Hgn_KineticAutoGun", "Weapon_FrontGun", "Fire")`  
`StartSubSystemWeaponConfig(NewSubSystemType, "Hgn_BattleCruiserTurretedIonCannon", "Weapon_IonCan1", "Weapon_IonCan1")`

  
**Arguments**  

1.  **\<rShip\>** and **\<rSubSystem\>**: Reference to the ship or subsystem. Generally, this will be `NewShipType` or `NewSubSystemType`, respectively.
2.  **\<sWeapon\>**: The weapon to be mounted in the indicated sHardpoint. The value corresponds to the base name of the .wepn file.
3.  **\<sHardpoint\>**: The node on the model from where the weapon will fire, as coded in the ship's .hod file.
4.  **\<sAnimation\>**: The name given to one of the animations defined in the ship's .events file. The animation provides the muzzle flash, sound of firing, and other special effects related to firing.

  
**Related Pages:**  

[AddWeaponResult](FunctionAddWeaponResult.html)

[Function Reference](FunctionReference.html)

[StartWeaponConfig](FunctionStartWeaponConfig.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionStartShipWeaponConfig?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionStartShipWeaponConfig/history "Click to view recent edits to this page") :: [2006-02-04 17:13:58](http://wiki.hw2.info/FunctionStartShipWeaponConfig/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionStartShipWeaponConfig/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [RangerHW](RangerHW.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0857 seconds
