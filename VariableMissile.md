Homeworld 2 : [VariableMissile](VariableMissile.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Missile Variables**  
  
**Syntax**  

**\<MissileTable\> = StartMissileConfig()**  
**\<MissileTable\>.\<Variable\> = \<Value\>**  
(Can also be written as \<MissileTable\>\["\<Variable\>"\] = \<Value\>)

  
**Description:**  

This is a list of all variables present in .miss files but **not** present in .ship files. Missiles share a lot of variables with ships; I haven't duplicated those here, but someone else may want to. There may also be a few variables here that show up in both types of files, but aren't listed on the [Ship Variables](VariableShip.html) page yet.

  
**Example:**  

`NewShipType = StartMissileConfig()`  
`NewShipType.mainEngineMaxSpeed = 300`

  
**Variables**  

See below...

  

-----

  
The following list needs a lot of work. If anyone has information about any of these values, or knows of any values that aren't on the list yet, please help fill in the details. Thanks\!  
  
**Variables**  

  - **weaponName = \<sName\>**: The name of the weapon that spawns this missile, such as "Vgr\_HeavyFusionMissileLauncher". Note that multi-stage missiles have the same **WeaponName** for each stage; for example, both "Hgn\_ClusterTorpedoA" and "Hgn\_ClusterTorpedoB" have "Hgn\_TorpedoLauncher" as their weaponName.
  - **lifeTime = \<fTime\>**: How long, in seconds, this munition will exist before it vanishes.
  - **launchTime = \<fTime\>**: How long, in seconds, it takes for this munition to launch. It won't start changing direction, aquiring targets, etc. until this time has passed. Seems to be used to provide a period for the launch animation (if any) to play, but may have other uses.
  - **detectionDistance = \<fDistance\>**: Maximum range at which this munition can detect and aquire targets. You can do some very evil things with this.
  - **clusterDistance = \<fDistance\>**: Range from **target** at which this munition will detonate and release its submunitions.
  - **numberSubMunitions = \<iNrof\>**: Number of submunition packages this munition carries. For example, a multistage missile would have 1 and a Hiigaran cluster torpedo has 4.
  - **subMunitionName = \<sName\>**: Name of the submunition package to spawn when this munition detonates, for example, "Hgn\_ClusterTorpedoB".
  - **clusterAngle = \<?\>**: Probably the angle to deploy submunitions at.
  - **proximityDetonationDist = \<fDistance\>**: I can't get this to work.
  - **spiralsPerSecondMin = \<?\>**
  - **spiralsPerSecondMax = \<?\>**
  - **targetAngle = \<?\>**
  - **density = \<?\>**

  
**Related Pages:**  

[Ship Variables](VariableShip.html)

[StartMissileConfig()](FunctionStartMissileConfig.html)

There are 2 comments on this page. \[[Display comments](http://wiki.hw2.info/VariableMissile?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableMissile/history "Click to view recent edits to this page") :: [2006-04-24 23:21:37](http://wiki.hw2.info/VariableMissile/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableMissile/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ToxicFrog](ToxicFrog.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0960 seconds
