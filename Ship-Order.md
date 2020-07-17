Test page for Ship variable order documentation

- **displayedName = \<sShipName\>**
- **sobDescription = \<sDescription\>**
- **maxhealth = \<iHealth\>**
- **regentime = \<fTime\>**
- **minRegenTime = \<fTime\>**
- **sideArmourDamage = \<fMultiplier\>**
- **rearArmourDamage = \<fMultiplier\>**

- `setTacticsMults()`
- `setSpeedvsAccuracyApplied()`

- **isTransferable = \<bFlag\>**
- **SquadronSize = \<iSize\>**
- **buildBatch = \<iValue>**
- **formationSpacing = \<fDistance\>**
- **batchFormation = \<sStrikegroup>**
- ~**addedUnitCaps = \<iUnitCapsNumber\>**~ no longer used
- **paradeData = \<sName\>**
- **defaultROE = \<sROE>**
- **defaultStance = \<sStance>**
- holdSlots  

- **mass = \<fMass\>**
- **collisionMultiplier = \<fMultiplier\>**
- **mainEngineMaxSpeed = \<fSpeed\>**
- **rotationMaxSpeed = \<fSpeed\>**
- **thrusterAccelTime = \<fTime\>**
- **thrusterBrakeTime = \<fTime\>**
- **mainEngineAccelTime = \<fTime\>**
- **mainEngineBrakeTime = \<fTime\>**
- **rotationAccelTime = \<fTime\>**
- **rotationBrakeTime = \<fTime\>**
- **accelerationAngle = \<fAngle\>**
- **mirrorAngle = \<fAngle\>**
- **secondaryTurnAngle = \<fAngle\>**
- **maxBankingAmount = \<fAngle\>**
- **descendPitch = \<fAngle\>**
- **goalReachEpsilon = \<fDistance\>**
- **slideMoveRange = \<iRange\>**
- **controllerType = \<sControllerType\>**

- **tumbleStaticX = \<fAmount\>**
- **tumbleStaticY = \<fAmount\>**
- **tumbleStaticZ = \<fAmount\>**
- **tumbleDynamicX = \<fAmount\>**
- **tumbleDynamicY = \<fAmount\>**
- **tumbleDynamicZ = \<fAmount\>**
- **tumbleSpecialDynamicX = \<fAmount\>**
- **tumbleSpecialDynamicY = \<fAmount\>**
- **tumbleSpecialDynamicZ = \<fAmount\>** 

 **relativeMoveFactor = \<fMultiplier\>**

- **swayUpdateTime = \<fTime\>**
- **swayOffsetRandomX = \<fAmount\>**
- **swayOffsetRandomY = \<fAmount\>**
- **swayOffsetRandomZ = \<fAmount\>**
- **swayBobbingFactor = \<fAmount\>**
- **swayRotateFactor = \<fAmount\>**

- `setTargetBox()`

- `NewShipType.useLayoutBounds=1`
- `NewShipType.layoutBoundX=200`
- `NewShipType.layoutBoundY=1250`
- `NewShipType.layoutBoundZ=280`
- `NewShipType.layoutCenterX=0`
- `NewShipType.layoutCenterY=0`
- `NewShipType.layoutCenterZ=20`

- **dustCloudDamageTime = \<fTime\>**
- **nebulaDamageTime = \<fTime\>**

- **MinimalFamilyToFindPathAround = \<sFamilyName\>**
- **mirrorAboveManeuver = \<sManeuverName\>**
- **mirrorBelowManeuver = \<sManeuverName\>**
- `NewShipType.specialTurnLeftManeuver="EmergencyLeftTurn, NinetyDegLeftTurn, None"`
- `NewShipType.specialTurnRightManeuver="EmergencyRightTurn, NinetyDegRightTurn, None"`

- **BuildFamily = \<sBuildFamilyName\>**
- **AttackFamily = \<sAttackFamilyName\>**
- **DockFamily = \<sDockFamilyName\>**
- **AvoidanceFamily = \<sAvoidanceFamilyName\>**
- **DisplayFamily = \<sDisplayFamilyName\>**
- **AutoFormationFamily = \<sAutoFormationFamilyName\>**
- **CollisionFamily = \<sCollisionFamilyName\>**
- **ArmourFamily = \<sArmuorFamilyName\>**
- `NewShipType.CombatFamily="Fighter_Lance"`

- `setSupplyValue()

- `NewShipType.AttackPriorityMultiplier=0.96`
- **fighterValue = \<fAmount\>**
- **corvetteValue = \<fAmount\>**
- **frigateValue = \<fAmount\>**
- **neutralValue = \<fAmount\>**
- **antiFighterValue = \<fAmount\>**
- **antiCorvetteValue = \<fAmount\>**
- **antiFrigateValue = \<fAmount\>**
- **totalValue = \<fAmount\>**

- **buildCost = \<iCost\>**
- **buildTime = \<fTime\>**
- **buildPriorityOrder = \<iOrder\>**

- **retaliationRange = \<fRange\>**: Distance to an enemy unit within which this ship will move to engage if this ship is set to `defensive` or `aggressive` attack mode.
- **retaliationDistanceFromGoal = \<fDistance\>**:
- **visualRange = \<fRange\>**:
- **prmSensorRange = \<fRange\>**: Range of the primary sensors, shown in the Sensor Manager by the blue sphere.
- **secSensorRange = \<fRange\>**: Range of the secondary sensors. This range is always greater than the primary sensors range. Secondary sensors are not shown in the Sensors Manager, and not all enemy ships appear in the secondary sensors range.
- **detectionStrength = \<fStrength\>** Detection strength used on ships in visual range. If the detection on a ship is higher than the cloaking, then it is visible.  

- **TOIcon = \<sIconName\>**: The Tactical Overlay icon to use. Known values are "InvertedY", "Square", "Diamond", "Hexagon", "InvertedPentagon", "Triangle", "Parallelogram", and "Rectangle".
- **TOScale = \<fScale\>**: Ship's screen size multiplied by this scale for final on-screen size.
- **TODistanceFade0 = \<fDistance\>**
- **TODistanceDisappear0 = \<fDistance\>**
- **TODistanceFade1 = \<fDistance\>**
- **TODistanceDisappear1 = \<fDistance\>**
- **TODistanceFade2 = \<fDistance\>**
- **TODistanceDisappear2 = \<fDistance\>**
- **TOGroupScale = \<fScale\>**: Group's screen size multiplied by this for final on-screen size.
- **TOGroupMergeSize = \<fSize\>**: Screen size at which a group's TOs will be merged. Measured in percentage of screen size.
- **mouseOverMinFadeSize = \<fSize\>**: Size of ship where the mouseover starts to fade, in screen percentage. Must be smaller that "MouseOver Max Fade Size".
- **mouseOverMaxFadeSize = \<fSize\>**: Size of ship where the mouseover is totally faded.
- **healthBarStyle = \<iStyle\>** The visual style of the health bar. By default this can only be either 0, 1, or 2.
- **nlips = \<fScale\>**: The non-linear scaling factor.
- **nlipsRange = \<fRange\>**: If the camera distance is less than this entry, then the N-LIPS value is used.
- **nlipsFar = \<fRange\>**: The second stage N-LIPS value. This is used when objects are within this distance.
- **nlipsFarRange = \<fRange\>**: The camera distance at which the N-LIPS Far value kicks in. Between N-LIPS Range and N-LIPS Far Range, the nlips value is linearly interpolated between N-LIPS and N-LIPS Far.
- **SMRepresentation = \<sRepresentation\>**: The appearance of the ship on the Sensor Manager. Can be either `HardDot` or `Mesh`
- `NewShipType.pixelSize=2.5`
- `NewShipType.pixelColour={0.69411, 0.545, 0.41176, 1.0}`
- `NewShipType.SMFadeDistance = 150000`
- `NewShipType.SMFadeMinAlpha = 0.1`
- `NewShipType.SMPixelSize = 2.5`

- **AlwaysInRenderList = \<bAlways\>**: 1 or 0, if set to 1 the ship will be always visible in the detector map even for enemies
- **meshRenderLimit = \<fDistance\>**: The screenspace size that defines when the mesh stops rendering and only TO remains. The distance at which the ship disappears from view.
- **dotRenderLimit = \<fDistance\>**: The camera distance at which the dot stops being rendered.
- **visibleInSecondary = \<bVisible\>**: Relic User: Is this object's mesh visible when spotted with secondary sensors? 0 = Not visible in secondary sensors. 1 = Visible in secondary sensors. [Need to verify.]
- **minLOD = \<fLevel\>**: Minimum level of detail. Range: 0 - 1. Default: 0.1.
- **goblinsStartFade = \<fDistance\>**: rsaville: at this distance the goblins will start to fade off the ship. The distance at which the ship's textures begin to fade.
- **goblinsOff = \<fDistance\>**: rsaville: At this distance the goblins turn off. The distance at which the ship's textures disappear.
- **upLOD = \<nDistance\>**: When the camera moves closer than this, increase the LOD. Not sure if it's a Float or an Int. Can be defined multiple times for multiple levels of detail; most ships have three upLOD and downLOD lines.
- **downLOD = \<nDistance\>**: Similar to above, but **decreases** the LOD when the camera moves **farther** than the specified distance.
- **minimumZoomFactor = \<fFactor\>**: Adjusts how close the camera can get to a ship. 1.0 is normal, 0.75 means the camera can get 75% closer. for example. [MinimumZoomFactor](MinimumZoomFactor) is based on the collision sphere of the ship. So 1.0 is zoomed in all the way such that the collision sphere hits the edges of the screen.

- **selectionLimit = \<fRange\>**: Screen area below which object is unselectable, in normalized screen area. The object may only be selected when its distance from the camera is less than or equal to this number in meters.
- **preciseSelectionLimit = \<fRange\>**: Screen area above which to do precise selections, in normalized screen area.
- **preciseATILimit = \<fRange\>** Some sort of a range.
- **selectionPriority = \<iPriority\>** Some type of a priority. 0 means you can't select a ship using the mouse.
- **militaryUnit = \<bIsMilitary\>**: 1 if it's a military unit, 0 if it's civilian (harvesters, etc). Only of relevance for the Military Selection Priority setting as far as I know.



- **canBlink = \<bEnable\>**: Can Blink in Sensors Manager.
- `NewShipType.shadowType=2`
- **alternativeHyperspaceV = \<sHyperspaceVisual\>**: Hyperspace visual effect file override.
- **alternativeHyperspaceA = \<sHyperspaceSound\>**: Hyperspace audio effect file override.
- **alternativeHyperspaceTime = \<fHyperspaceTime\>**: Hyperspace effect duration override.
- `NewShipType.blobName="$1575"`
- **blobNamePriority = \<iPriority\>**
- **SMHighlightDistMin = \<fDistance\>**: Cedric Lee: Minimum distance between ship and camera before SM ship highlighting starts kicking in. Leave this blank for no highlighting.
- **SMHighlightDistMax = \<fDistance\>**: Cedric Lee: Maximum distance between ship and camera at which the SM ship highlighting reaches its max. The max alpha is a SM specific tuning value. Leave this blank for no highlighting.

- **nbRestrictedHardpoints = \<iNumberOfHardpoints\>**: Number of Restricted Hardpoints. smmatte: currently only used by the mothership because of keeper subsystem.

- `addAbility(NewShipType,"MoveCommand",1,0)`
- `addAbility(NewShipType,"CanDock",1,1)`

- **dockTimeBetweenTwoFormations = \<fTime\>**
- **dockTimeBeforeStart = \<fTime\>**
- **dockNrOfShipsInDockFormation = \<iNumberOfShips\>**
- **dockFormation = \<sFormationName\>**: Formation used while the ship waits to dock. Typically has a value of `dockline`.
- **queueFormation = \<sFormationName\>** (e.g. "dockline")
- **dontDockWithOtherRaceShips = \<bEnable\>**: This allows you to disable docking with ships that are not of the same race. Needs to be enabled for most frigate and up ships, except the single player ships. (Otherwise, you would be able to recycle ships.)
- **ignoreRaceWhenDocking = \<bEnable\>**: 0 = cannot dock with allies of another race, 1 = can dock with allies of another race.

- `addAbility(NewShipType,"CanLaunch")`

- **launchTimeBetweenTwoFormations = \<fTime\>**
- **launchTimeBeforeStart = \<fTime\>**
- **launchNrOfShipsInDockFormation = \<iNumberOfShips\>**
- **launchFormation = \<sFormationName\>**: Formation used after the ship launches. Typically has a value of `dockline`.

- `addAbility(NewShipType,"ParadeCommand",1)`
- `addAbility(NewShipType,"WaypointMove")`
- `addAbility(NewShipType,"CanAttack"...)`
- `addAbility(NewShipType,"GuardCommand",1,3000,500)`
- `addAbility(NewShipType,"HyperspaceViaGateCommand",1,3,1,0.3)`
- `addAbility(NewShipType,"RetireAbility",1,0)`
- `LoadModel(NewShipType,1)`

- `NewShipType.canJoinStrikeGroup=0`

- `StartShipWeaponConfig(NewShipType,"Hgn_KineticAutoGun","Weapon_FrontGun","Fire")`
- `addShield(NewShipType,"EMP",75,20)`
- `StartShipHardPointConfig()`
- `SpawnSalvageOnDeath()`

- `NewShipType.battleScarCoverage=2`
- `NewShipType.battleScarBudgetLow = 400`
- `NewShipType.battleScarBudgetNext = 600`
- **sobDieTime = \<fTime\>**: Time between when a ship loses all it's health and when the ship is removed from the renderlist.
- **sobSpecialDieTime = \<fTime\>**
- **specialDeathSpeed = \<fSpeed\>**: Speed above which there will be a chance on a special death (used for interceptors spawning a fire trail
- **chanceOfSpecialDeath = \<fChance\>**: Chance of a special death. Must be between 0 and 1.
- **deadSobFadeTime = \<fMultiplier\>**: Multiplier [0..1] that is used to compute the time it takes for a dead sob to fade out. The fade time is computed by multiplying this with sobDieTime.
- **shipHoldActive = \<bEnable\>**: By default, ship holds are active if the ship hold ability is present. Set this to 0 to disable docking-mouse-over.
- `NewShipType.trailLinger=3`
- `NewShipType.normalCollisionDamageMultiplier = 2`

- `setEngineTrail()`
- `setEngineBurn()`
- `setEngineGlow()`
- `loadShipPatchList()`

- `NewShipType.allowScuttle=0`
- `NewShipType.minFalloffDamageDist=1450`
- `NewShipType.maxFalloffDamageDist=1450*1.5`
- `NewShipType.maxFalloffScuttleDamageDist=1450*3`
- `NewShipType.explosiveScuttleDamageOnDeath=3302*3`
- `NewShipType.maxFalloffForce=500*10`
- `NewShipType.explosiveDamageOnDeath=660*3`

- `NewShipType.agileFlight=1`
- `NewShipType.canRetireSubSystems=1`
- `NewShipType.canSurround=1`
- `NewShipType.hideNormalAttackUICooldown=1`
- `NewShipType.homingDelay=0.5`
- `NewShipType.homingDistance=2000`
- `NewShipType.noCombatGrouping=1`
- `NewShipType.radiusDamageEvadeMod=1.1`
- `NewShipType.strikeGroupRadius=350`
- `NewShipType.strikeGroupSpeed=5000`
- `NewShipType.unavailableWhenCaptured=1`