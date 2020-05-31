**Homeworld Remastered Karos Graveyard** : [ErrorMessages](ErrorMessages)

Note: I've tried my best to guess which items are varaibles, which are functions, and which libraries they belong to. Please fix any errors or update the list with new information.  
Note: three question marks ("???") mean I don't know, or am unsure about the accuracy of my guess.  
  

-----

  

##### Legend

  

**\<Namespace\>** *\<Library File\>* (\<Usage Context\>)  

**Functions**  
\<Function\>  

"\<Error Message\>"  

\<Function\>  
\<Function\>  
...  
**Variables**  
\<Variable\>  
\<Variable\>  
\<Variable\>  
...

  

-----

  

##### List

  
**???** *"EngineBurn.cpp"*  

**Functions**  
[setEngineBurn](FunctionsetEngineBurn)  

"Invalid type for first arguement"

  
  
**???** *"EngineGlow.cpp"*  

**Functions**  
[setEngineGlow](FunctionsetEngineGlow)  

"Invalid type for first arguement"  
"Invalid type for eighth arguement - glowColour"  
"Invalid type for seventh arguement - maxBlur"  
"Invalid type for sixth arguement - blurFullOnDistance"  
"Invalid type for fifth arguement - blurStartDistance"  
"Invalid type for fourth arguement - flickerFrequency"  
"Invalid type for fourth arguement - flickerMax"  
"Invalid type for third arguement - flickerMin"  
"Invalid type for second arguement - maxTranslation"

  
  
**???** *"EngineTrailSystem.cpp"*  

**Functions**  
[setEngineTrail](FunctionsetEngineTrail)  

"Invalid type for second arguement - diameterFactor"  
"Invalid type for second arguement - ufactor"  
"Invalid type for second arguement - uscrollFactor"  
"Invalid type for second arguement - bulgeFrequency"  
"Invalid type for second arguement - textureName"  
"Invalid type for second arguement - lingerTime"  
"Invalid type for second arguement - index"  
"Invalid type for first arguement"

  
  
**???** *"gameSettings.cpp"*  

**Functions**  
[SetGameOption](FunctionSetGameOption)  
[SetGameType](FunctionSetGameType)  
[SetPlayerReady](FunctionSetPlayerReady)  
[SetPlayerRaceID](FunctionSetPlayerRaceID)  
[SetPlayerName](FunctionSetPlayerName)  
[SetPlayerColour](FunctionSetPlayerColour)  
[SetPlayerTeam](FunctionSetPlayerTeam)  
[SetPlayerToAI](FunctionSetPlayerToAI)  
[SetPlayerToHuman](FunctionSetPlayerToHuman)  
[GetPlayerCount](FunctionGetPlayerCount)  
[GetPlayerLocalIndex](FunctionGetPlayerLocalIndex)  
[SetRecordedGame](FunctionSetRecordedGame)  
[SetCampaignLoad](FunctionSetCampaignLoad)  
[SetCampaignLevelIndex](FunctionSetCampaignLevelIndex)  
[SetCampaignLevel](FunctionSetCampaignLevel)  
[SetSkirmishLoad](FunctionSetSkirmishLoad)  
[SetSkirmishLevel](FunctionSetSkirmishLevel)  
[GetMPScenarioName](FunctionGetMPScenarioName)  
[GetMPScenarioCount](FunctionGetMPScenarioCount)

  
  
**luaappmainui** *???* (Autoexec, UI)  

Possibly the same functions as luagamemainui.

  
  
**luaappmisc** *???* (Autoexec, UI)  

**Functions**  
[GetVersionInfo](FunctionGetVersionInfo)  
[movieOutputDirectory](FunctionmovieOutputDirectory)  
[movieOverExpose](FunctionmovieOverExpose)  
[movieFileType](FunctionmovieFileType)  
[movieRecorderStop](FunctionmovieRecorderStop)  
[movieRecorderStart](FunctionmovieRecorderStart)

  

**luagamesettings** *???* (Autoexec, Gamerule)  

**Functions**  
[EnableBuildInBadges](FunctionEnableBuildInBadges)  
[GetGameSettingAsNumber](FunctionGetGameSettingAsNumber)  
[GetGameSettingAsString](FunctionGetGameSettingAsString)  
[GetGameRubric](functionGetGameRubric)  
???[dumpPlayBalanceStats](FunctiondumpPlayBalanceStats)  
**Variables**  
GR\_MULTIPLAYER GR\_MULTIPLAYER  
GR\_SKIRMISH GR\_SKIRMISH  
GR\_CAMPAIGN GR\_CAMPAIGN

  
  
**luagamemainui** *???* (Autoexec)  

**Functions**  
[bindup](Functionbindup)  
[bind3](Functionbind3)  
[bind2](Functionbind2)  
[bind1](Functionbind1)  
[MainUI\_UserEventData2](FunctionMainUI_UserEventData2)  
[MainUI\_UserEventData](FunctionMainUI_UserEventData)  
[MainUI\_UserEvent](FunctionMainUI_UserEvent)  
[MainUI\_PopAllEnabledCommandStates](FunctionMainUI_PopAllEnabledCommandStates)  
[MainUI\_PopEnabledCommandState](FunctionMainUI_PopEnabledCommandState)  
[MainUI\_PushEnabledCommandState](FunctionMainUI_PushEnabledCommandState)  
[MainUI\_DisableCommand](FunctionMainUI_DisableCommand)  
[MainUI\_DisableAllCommands](FunctionMainUI_DisableAllCommands)

  
**???** *???*  

**Functions**  
[AddSubtitleEvent](FunctionAddSubtitleEvent)  
[AddSpeechEvent](FunctionAddSpeechEvent)  
[AddLocalizedText](FunctionAddLocalizedText)  
[SetSpeechFolder](FunctionSetSpeechFolder)  
**Variables**  
Actor\_LocationCard  
Actor\_Talorn  
Actor\_AllShips3  
Actor\_AllShips2  
Actor\_AllShips  
Actor\_Bentusi  
Actor\_Chimera  
Actor\_Keeper  
Actor\_Makaan  
Actor\_FleetCommand  
Actor\_FleetIntel

  
**statlogging** *???* (Autoexec, UI, Gamerule, AI)  

**Functions**  
[Stats\_ShipsCapturedInRUs](FunctionStats_ShipsCapturedInRUs)  
[Stats\_ShipsLostInRUs](FunctionStats_ShipsLostInRUs)  
[Stats\_ShipsCreatedInRUs](FunctionStats_ShipsCreatedInRUs)  
[Stats\_SquadronsMax](FunctionStats_SquadronsMax)  
[Stats\_SquadronsQueued](FunctionStats_SquadronsQueued)  
[Stats\_SquadronsActive](FunctionStats_SquadronsActive)  
[Stats\_ShipsCaptured](FunctionStats_ShipsCaptured)  
[Stats\_ShipsFirstBuilt](FunctionStats_ShipsFirstBuilt)  
[Stats\_ShipsLost](FunctionStats_ShipsLost)  
[Stats\_ShipsCreated](FunctionStats_ShipsCreated)  
[Stats\_SubsystemsBuiltInRUs](FunctionStats_SubsystemsBuiltInRUs)  
[Stats\_HarvestersBuiltInRUs](FunctionStats_HarvestersBuiltInRUs)  
[Stats\_BuildShipsBuiltInRUs](FunctionStats_BuildShipsBuiltInRUs)  
[Stats\_TotalShipsBuiltInRUs](FunctionStats_TotalShipsBuiltInRUs)  
[Stats\_TotalSquadLossesInRUs](FunctionStats_TotalSquadLossesInRUs)  
[Stats\_TotalSquadKillsInRUs](FunctionStats_TotalSquadKillsInRUs)  
[Stats\_TotalLossesInRUs](FunctionStats_TotalLossesInRUs)  
[Stats\_TotalKillsInRUs](FunctionStats_TotalKillsInRUs)  
[Stats\_OwnShipsCapturedInRUs](FunctionStats_OwnShipsCapturedInRUs)  
[Stats\_EnemyShipsCapturedInRUs](FunctionStats_EnemyShipsCapturedInRUs)  
[Stats\_SubsystemsBuilt](FunctionStats_SubsystemsBuilt)  
[Stats\_HarvestersBuilt](FunctionStats_HarvestersBuilt)  
[Stats\_BuildShipsBuilt](FunctionStats_BuildShipsBuilt)  
[Stats\_TotalShipsBuilt](FunctionStats_TotalShipsBuilt)  
[Stats\_TributeDonated](FunctionStats_TributeDonated)  
[Stats\_TributeReceived](FunctionStats_TributeReceived)  
[Stats\_GatheredRUSalvage](FunctionStats_GatheredRUSalvage)  
[Stats\_GatheredRUNebula](FunctionStats_GatheredRUNebula)  
[Stats\_GatheredRUDustCloud](FunctionStats_GatheredRUDustCloud)  
[Stats\_GatheredRUAsteroid](FunctionStats_GatheredRUAsteroid)  
[Stats\_GatheredRUs](FunctionStats_GatheredRUs)  
[Stats\_SpentRUs](FunctionStats_SpentRUs)  
[Stats\_TimeKilled](FunctionStats_TimeKilled)  
[Stats\_TotalLosses](FunctionStats_TotalLosses)  
[Stats\_TotalKills](FunctionStats_TotalKills)  
[Stats\_OwnShipsCaptured](FunctionStats_OwnShipsCaptured)  
[Stats\_EnemyShipsCaptured](FunctionStats_EnemyShipsCaptured)  
[Stats\_ResearchRUValue](FunctionStats_ResearchRUValue)  
[Stats\_ResearchCount](FunctionStats_ResearchCount)  
[Stats\_ResearchTotal](FunctionStats_ResearchTotal)  
[Stats\_DumpFramesToDisk](FunctionStats_DumpFramesToDisk)  
[Stats\_PlayerAt](FunctionStats_PlayerAt)  
[Stats\_PlayerCount](FunctionStats_PlayerCount)  
[Stats\_TotalDuration](FunctionStats_TotalDuration)

  
**???** *???*  

**Functions**  
[GetUnitCapMaxForFamily](FunctionGetUnitCapMaxForFamily)  
[GetUnitCapForFamily](FunctionGetUnitCapForFamily)  
[GetUnitCapFamilyId](FunctionGetUnitCapFamilyId)  
[HighestPrioritySubSystem](FunctionHighestPrioritySubSystem)  
[FindHighDemandSubSystem](FunctionFindHighDemandSubSystem)  
[SubSystemDemandAdd](FunctionSubSystemDemandAdd)  
[SubSystemDemandGet](FunctionSubSystemDemandGet)  
[SubSystemDemandSet](FunctionSubSystemDemandSet)  
[SubSystemDemandClear](FunctionSubSystemDemandClear)  
[HighestPriorityShip](FunctionHighestPriorityShip)  
[FindHighDemandShip](FunctionFindHighDemandShip)  
[ShipDemandMaxByClass](FunctionShipDemandMaxByClass)  
[ShipDemandSetByClass](FunctionShipDemandSetByClass)  
[ShipDemandAddByClass](FunctionShipDemandAddByClass)  
[ShipDemandAdd](FunctionShipDemandAdd)  
[ShipDemandGet](FunctionShipDemandGet)  
[ShipDemandSet](FunctionShipDemandSet)  
[ShipDemandClear](FunctionShipDemandClear)  
[BuildSubSystemOnShip](FunctionBuildSubSystemOnShip)  
[BuildShipCanBuild](FunctionBuildShipCanBuild)  
[BuildShipHasSubSystem](FunctionBuildShipHasSubSystem)  
[BuildShipType](FunctionBuildShipType)  
[BuildShipAt](FunctionBuildShipAt)  
[BuildShipCount](FunctionBuildShipCount)  
[RetireSubSystem](FunctionRetireSubSystem)  
[CarrierProductionSubSystem](FunctionCarrierProductionSubSystem)  
[CarrierAt](FunctionCarrierAt)  
[CarrierCount](FunctionCarrierCount)  
[CancelBuild](FunctionCancelBuild)  
[CanBuildSubSystemEver](FunctionCanBuildSubSystemEver)  
[CanBuildSubSystem](FunctionCanBuildSubSystem)  
[CanBuildEver](FunctionCanBuildEver)  
[CanBuild](FunctionCanBuild)  
[BuildSubSystem](FunctionBuildSubSystem)  
[Build](FunctionBuild)  
[NumShipsBuildingSubSystems](FunctionNumShipsBuildingSubSystems)  
[NumShipsBuildingShips](FunctionNumShipsBuildingShips)  
[NumShipsBuilding](FunctionNumShipsBuilding)  
[IsBuildShipAvailable](FunctionIsBuildShipAvailable)  
[RemoveStalledBuildItems](FunctionRemoveStalledBuildItems)

  
**???** *???*  

**Functions**  
[UnderAttackThreat](FunctionUnderAttackThreat)  
[UnderAttackValue](FunctionUnderAttackValue)  
[UnderAttack](FunctionUnderAttack)  
[LastTimeAttack](FunctionLastTimeAttack)  
[HaveBeenAttacked](FunctionHaveBeenAttacked)  
[GetChosenEnemy](FunctionGetChosenEnemy)  
[AttackNow](FunctionAttackNow)  
**Variables**  
ACAPSHIPPRODUCTION  
FRIGATEPRODUCTION  
BCIONBEAMTURRET  
HEAVYFUSIONMISSILELAUNCHERBC

  
**???** *???* (AI)  

**Variables**  
player\_total  
player\_max  
player\_min  
player\_all  
player\_ally  
player\_enemy  
These look like variables.  
Player\_Self  
Player\_IsEnemy  
PlayersMilitary\_AntiFrigate  
PlayersMilitary\_AntiCorvette  
PlayersMilitary\_AntiFighter  
PlayersMilitary\_Threat  
PlayersMilitary\_Total  
PlayersMilitary\_Frigate  
PlayersMilitary\_Corvette  
PlayersMilitary\_Fighter  
[PlayersUnitTypeCount](PlayersUnitTypeCount)  
[PlayersMilitaryPopulation](PlayersMilitaryPopulation)  
[PlayersPopulation](PlayersPopulation)  
[PlayersAlive](PlayersAlive)  
[PlayersTotal](PlayersTotal)

  
**???** *???*  

These look like functions.  
[FindHighDemandResearch](FindHighDemandResearch)  
[ResearchDemandAdd](ResearchDemandAdd)  
[ResearchDemandGet](ResearchDemandGet)  
[ResearchDemandSet](ResearchDemandSet)  
[ResearchDemandClear](ResearchDemandClear)  
[GetResearchCount](GetResearchCount)  
[GetResearchName](GetResearchName)  
[NumResearchSubSystems](NumResearchSubSystems)  
[CancelResearch](CancelResearch)  
Research

  
**???** *???*  

These look like functions.  
[GetNumberOfIdleRefineries](GetNumberOfIdleRefineries)  
[IsSalvage](IsSalvage)  
[SetResourceDockFamily](SetResourceDockFamily)  
[CollectorCapacityOfRefineriesAtBlob](CollectorCapacityOfRefineriesAtBlob)  
[CollectorsAtBlob](CollectorsAtBlob)  
[GetActiveBlobAt](GetActiveBlobAt)  
[GetActiveBlobCount](GetActiveBlobCount)  
[GetActiveCollectorBlobs](GetActiveCollectorBlobs)  
[GetActiveCollectorSlots](GetActiveCollectorSlots)  
[GetNumCollecting](GetNumCollecting)

  
**???** *???* (AI)  

**Functions**  
[RemoveLeastNeededItem](FunctionRemoveLeastNeededItem)  
[Rand](FunctionRand)  
[RandomRange](FunctionRandomRange)  
[gameTime](FunctiongameTime)  
[setLevelOfDifficulty](FunctionsetLevelOfDifficulty)  
[getLevelOfDifficulty](FunctiongetLevelOfDifficulty)  
[getRace](FunctiongetRace)  
**Variables**  
LT\_STRING  
LT\_NUMBER  
LT\_TABLE  
CPUPLAYER

  
**luacpu** *???* (Gamerule)  

**Functions**  
[CPU\_RemoveResourceBlob](FunctionCPU_RemoveResourceBlob)  
[CPU\_SetDefendTargetCapturePriority](FunctionCPU_SetDefendTargetCapturePriority)  
[CPU\_SetDefendTargetRadius](FunctionCPU_SetDefendTargetRadius)  
[CPU\_SetDefendTargetPriority](FunctionCPU_SetDefendTargetPriority)  
[CPU\_SetAttackTargetPriority](FunctionCPU_SetAttackTargetPriority)  
[CPU\_AddDefendSobGroup](FunctionCPU_AddDefendSobGroup)  

"could not find sobgroup (%s)"  

[CPU\_RemoveDefendTarget](FunctionCPU_RemoveDefendTarget)  
[CPU\_AddDefendTarget](FunctionCPU_AddDefendTarget)  
[CPU\_RemoveSobGroup](FunctionCPU_RemoveSobGroup)  

"could not find sobgroup (%s)"  

[CPU\_AddSobGroup](FunctionCPU_AddSobGroup)  

"could not find sobgroup (%s)"  

[CPU\_DoFile](FunctionCPU_DoFile)  
[CPU\_DoString](FunctionCPU_DoString)  
[CPU\_EnableAll](FunctionCPU_EnableAll)  
[CPU\_Enable](FunctionCPU_Enable)  
[CPU\_GetVarString](FunctionCPU_GetVarString)  
[CPU\_GetVar](FunctionCPU_GetVar)  
[CPU\_IsDebugFlagSet](FunctionCPU_IsDebugFlagSet)  
[CPU\_SetDebugFlag](FunctionCPU_SetDebugFlag)  
[CPU\_GetDebugFlag](FunctionCPU_GetDebugFlag)  
[CPU\_SetDebugMode](FunctionCPU_SetDebugMode)  
[CPU\_SetDebugPlayer](FunctionCPU_SetDebugPlayer)  
[CPU\_SetDebug](FunctionCPU_SetDebug)  
[CPU\_Exist](FunctionCPU_Exist)  
**Variables**  
TT\_Refinery  
TT\_Builder  
TT\_MotherShip

  
**luanis** *???* (Gamerule)  

**Functions**  
[NISSetSkippable](FunctionNISSetSkippable)  
[NISDisableInterface](FunctionNISDisableInterface)  
[NISGetPlayingHandle](FunctionNISGetPlayingHandle)  
[NISComplete](FunctionNISComplete)  
[NISPlayFromGroup](FunctionNISPlayFromGroup)  

"group '%s' not found. Can't play NIS '%s'"  

[NISPlay](FunctionNISPlay)  
[NISDebug](FunctionNISDebug)  
[NISLoad](FunctionNISLoad)  
[NISSeekForward](FunctionNISSeekForward)  
[NISSeek](FunctionNISSeek)  
[NISHandle\_Invalid](FunctionNISHandle_Invalid)

  
**luanisdebug** *???*  

**Functions**  
[NISDebug\_ShowInfo](FunctionNISDebug_ShowInfo)  
[NISDebug\_PauseToggle](FunctionNISDebug_PauseToggle)  
[NISDebug\_CameraRelease](FunctionNISDebug_CameraRelease)  
[NISDebug\_RewindLots](FunctionNISDebug_RewindLots)  
[NISDebug\_Rewind](FunctionNISDebug_Rewind)  
[NISDebug\_PlayRelative](FunctionNISDebug_PlayRelative)  
[NISDebug\_Play](FunctionNISDebug_Play)

  
**???** *???*  

These look like variables.  
SMPTEOff  
SMPTEOn  
stayFadedAtEnd  
runScar  
setResourceValue  
setPlayer  
destroyEffect  
triggerEffect  
setEnginePower  
startEffectEvent  
ambientSoundVolume  
engineSoundVolume  
navlightPower  
navlightSpeed  
setInHyperspace  
hyperspaceOut  
hyperspaceIn  
trailMove  
trailZero  
hideUniverse  
pauseUniverse  
focus  
focusAtEnd  
newNIS  
setMADState  
meshAnimPause  
meshAnimStop  
meshAnimStart  
keepMovingAtEnd  
remainAtEnd  
lockLOD  
health  
fleetSpeechEvent  
speechEvent  
soundEvent  
SFXVolume  
speechSetDir  
fire  
haltAttack  
attack  
death  
musicStartAtEnd  
musicStop  
musicStartFade  
musicStart  
cameraLeave  
cameraFadeIn  
cameraBlendIn  
cameraCut  
vincible  
invincible  
show  
hide  
displayCard  
fadeSet  
fadeTo  
nisOut  
wideScreenOut  
wideScreenIn

  
**???** *???*  

These look like variables.  
listObjectiveItem  
listEvents

  
**LuaMenuSupport** *"MenuSupport.cpp"* (Autoexec, UI, Gamerule)  

**Functions**  
[UI\_SubtitleWide](FunctionUI_SubtitleWide)  
[UI\_SubtitleNarrow](FunctionUI_SubtitleNarrow)  
[FE\_FocusOnLastEvent](FunctionFE_FocusOnLastEvent)  
[UI\_StartGameWithSelectedLevel](FunctionUI_StartGameWithSelectedLevel)  
[FE\_TaskbarIgnoreProfilePhase](FunctionFE_TaskbarIgnoreProfilePhase)  
[FE\_GetCurrentPlayerIndex](FunctionFE_GetCurrentPlayerIndex)  
[FE\_NextTutorial](FunctionFE_NextTutorial)  
[FE\_Retire](FunctionFE_Retire)  
[FE\_LoadGameScreen\_RecordedGame](FunctionFE_LoadGameScreen_RecordedGame)  
[FE\_LoadGameScreen\_Campaign](FunctionFE_LoadGameScreen_Campaign)  
[FE\_SaveGameScreen\_Campaign](FunctionFE_SaveGameScreen_Campaign)  
[FE\_LoadGameScreen](FunctionFE_LoadGameScreen)  
[FE\_SaveGameScreen](FunctionFE_SaveGameScreen)  
[FE\_RestartGame](FunctionFE_RestartGame)  
[FE\_ExitToWindows](FunctionFE_ExitToWindows)  
[FE\_ExitToMainMenu](FunctionFE_ExitToMainMenu)  
[Profile\_UnlockMovies](FunctionProfile_UnlockMovies) singleplayer only  
[Profile\_UnlockAll](FunctionProfile_UnlockAll) singleplayer only  
[Profile\_SetMissionsComplete](FunctionProfile_SetMissionsComplete) singleplayer only  
[Profile\_SetSingleMissionComplete](FunctionProfile_SetSingleMissionComplete) singleplayer only  
[FE\_ExitToMainMenuYes](FunctionFE_ExitToMainMenuYes) Only in the demo.

  
**luagameio** *??? "MenuSupport.cpp"* (UI, Autoexec)  

**Functions**  
[SaveRecordedGame](FunctionSaveRecordedGame)  
[LoadRecordedGame](FunctionLoadRecordedGame)  
[RecordGame](FunctionRecordGame)  
[LoadGame](FunctionLoadGame)  
[SaveDetGame](FunctionSaveDetGame)  
[SaveGame](FunctionSaveGame)

  
**luagamemisc** *???* (UI, Autoexec)  

**Functions**  
???[All](FunctionAll)  
[ClearAllControlGroups](FunctionClearAllControlGroups)  
[ClearSelectedFromControlGroups](FunctionClearSelectedFromControlGroups)  
[SelectNextIdleHarvester](FunctionSelectNextIdleHarvester)  
[Pebble\_Distribute](FunctionPebble_Distribute)  
[Enable\_Pebble\_Distribution](FunctionEnable_Pebble_Distribution)  
[Camera\_PanCmd](FunctionCamera_PanCmd)  
[UI\_ToggleScreenGameRubrick](FunctionUI_ToggleScreenGameRubrick)  
[LODFX\_ForceFull](FunctionLODFX_ForceFull)  
[LOD\_SetAllowGoblins](FunctionLOD_SetAllowGoblins)  
[LOD\_SetDesiredFPS](FunctionLOD_SetDesiredFPS)  
[LOD\_SetEnabled](FunctionLOD_SetEnabled)  
[RecorderFastForwardToggle](FunctionRecorderFastForwardToggle)  
[RecorderPauseUniverse](FunctionRecorderPauseUniverse)  
[RecorderSwitchPlayer](FunctionRecorderSwitchPlayer)  
[SendPauseSubSystemOrder](FunctionSendPauseSubSystemOrder)  
[SendPauseShipOrder](FunctionSendPauseShipOrder)  
[SendCancelSubSystemOrder](FunctionSendCancelSubSystemOrder)  
[SendCancelShipOrder](FunctionSendCancelShipOrder)  
[SendBuildOrder](FunctionSendBuildOrder)  
[SelectBuildFacility](FunctionSelectBuildFacility)  
[ClearTOSettings](FunctionClearTOSettings)  
[SetTOSettings](FunctionSetTOSettings)  
[Sound\_ToggleSpeech](FunctionSound_ToggleSpeech)  
[Sound\_ToggleMusic](FunctionSound_ToggleMusic)  
[Sound\_Reload](FunctionSound_Reload)  
[gamemisc\_dumprules](Functiongamemisc_dumprules)  
[leaveStrikeGroup](FunctionleaveStrikeGroup)  
[formStrikeGroup](FunctionformStrikeGroup)  
[pause](Functionpause)  
[sharedVision](FunctionsharedVision)  
[setAlliance](FunctionSetAlliance)  
[proposeAlliance](FunctionproposeAlliance)  
[persistentFeedback](FunctionpersistentFeedback)  
[debugRegionMode](FunctiondebugRegionMode)  
[statMonLog](FunctionstatMonLog)  
[statMon](FunctionstatMon)  
[getSyncCheckingLevel](FunctiongetSyncCheckingLevel)  
[setOutOfSync](FunctionsetOutOfSync)  
[setMinLOD](FunctionsetMinLOD)  
[setDetailLevel](FunctionsetDetailLevel)  
[setGoblinTol](FunctionsetGoblinTol)  
[toggleGoblins](FunctiontoggleGoblins)  
[toggleEngineBurns](FunctiontoggleEngineBurns)  
[cameraCollision](FunctioncameraCollision)  
[maxActiveLights](FunctionmaxActiveLights)  
[toggleNavLights](FunctiontoggleNavLights)  
[goblinAlphaInterp](FunctiongoblinAlphaInterp)  
[showNISDebug](FunctionshowNISDebug)  
[Scar\_ReloadFile](FunctionScar_ReloadFile)  
[Scar\_Reload](FunctionScar_Reload) Scar\_Reload Scar\_Reload\]\]\]\]  
**Variables**  
PS\_ModDown  
PS\_ModUp  
PS\_Right  
PS\_Left  
PS\_Down  
PS\_Up  
TO\_RallyPointsAll

  
**lualoadlevel** *"LuaLoadLevel.cpp"* (Level)  

**Functions**  
[addPath](FunctionaddPath)  

"Incorrect type for parameter"  

[setFXWind](FunctionsetFXWind)  
[setNebulaAmbient](FunctionsetNebulaAmbient)  
[setDustCloudAmbient](FunctionsetDustCloudAmbient)  
[addReactiveFleetResourceSlot](FunctionaddReactiveFleetResourceSlot)  
[addReactiveFleetSlot](FunctionaddReactiveFleetSlot)  
[addAmbientSound](FunctionaddAmbientSound)  
[addCloud](FunctionaddCloud)  
[addPebble](FunctionaddPebble)  
[setWorldBoundsOuter](FunctionsetWorldBoundsOuter)  
[setWorldBoundsInner](FunctionsetWorldBoundsInner)  

"Invalid inner value, check .level file"  
"Invalid centre value, check .level file"  

[setSensorsManagerCameraDistances](FunctionsetSensorsManagerCameraDistances)  
[setSensorsThreshold](FunctionsetSensorsThreshold)  
[setMaxCameraDistance](FunctionsetMaxCameraDistance)  
[loadBackground](FunctionloadBackground)  
[addAxisAlignBox](FunctionaddAxisAlignBox)  
[addSphere](FunctionaddSphere)  
[addPoint](FunctionaddPoint)  
[addNebula](FunctionaddNebula)  
[addDustCloud](FunctionaddDustCloud)  
[addSalvage](FunctionaddSalvage)  
[addCamera](FunctionaddCamera)  
[addAsteroid](FunctionaddAsteroid)  
[addResourcePatch](FunctionaddResourcePatch)  
[addToSOBGroup](FunctionaddToSOBGroup)  
[createSOBGroup](FunctioncreateSOBGroup)  
[addMissile](FunctionaddMissile)  
[addSquadron](FunctionaddSquadron)

  
**luarender** *???* (Autoexec)  

**Functions**  
[ReloadBattleScarTextures](FunctionReloadBattleScarTextures)  
[EnableATIDisplay](FunctionEnableATIDisplay)  
[PixelHeight](FunctionPixelHeight)  
[PixelWidth](FunctionPixelWidth)  
[Wireframe](FunctionWireframe)  
[GetFOWVis](FunctionGetFOWVis)  
[FOWVis](FunctionFOWVis)  
[ShowInfo](FunctionShowInfo)  
[ShowWeaponDebug](FunctionShowWeaponDebug)  
[ShowResourceDebug](FunctionShowResourceDebug)  
[ShowUnitCaps](FunctionShowUnitCaps)  
[ShowPathTolerance](FunctionShowPathTolerance)  
[ShowShipDebug](FunctionShowShipDebug)  
[ShowLevelVolumes](FunctionShowLevelVolumes)  
[ShowBattleScar](FunctionShowBattleScar)  
[ShowBackground](FunctionShowBackground)  
[RenderShips](FunctionRenderShips)  
[RenderEffects](FunctionRenderEffects)  
[ShowEngines](FunctionShowEngines)  
[ShowAIPaths](FunctionShowAIPaths)  
[setForcedLODLevel](FunctionsetForcedLODLevel)  
[setForceLOD](FunctionsetForceLOD)

  
**luashipdebug** *???*  

These look like functions.  
[NumSubSystemsQ](NumSubSystemsQ)  
[NumSubSystems](NumSubSystems)  
[NumSquadronsFamilyQ](NumSquadronsFamilyQ)  
[NumSquadronsFamily](NumSquadronsFamily)  
[NumSquadronsQ](NumSquadronsQ)  
[NumSquadrons](NumSquadrons)  
[CanResearch](CanResearch)  
[IsResearchDone](IsResearchDone)  
[IsResearchAvailable](IsResearchAvailable)  
[IsResearchBusy](IsResearchBusy)  
[GetRU](GetRU)

  
**??? MadState** *"MADState.cpp"*  

**Functions**  
[setJointVisible](FunctionsetJointVisible)  
[isAnimRunning](FunctionisAnimRunning)  
[getAnimLength](FunctiongetAnimLength)  
[endEffect](FunctionendEffect)  
[startEffect](FunctionstartEffect)  
[trackGunJoint](FunctiontrackGunJoint)  
[getLoopCount](FunctiongetLoopCount)  
[setLoopCount](FunctionsetLoopCount)  
[getTime](FunctiongetTime)  
[setTime](FunctionsetTime)  
[getPauseTime](FunctiongetPauseTime)  
[setPauseTime](FunctionsetPauseTime)  
[unpauseAnim](FunctionunpauseAnim)  
[pauseAnim](FunctionpauseAnim)  
[stopAnim](FunctionstopAnim)  
[startParamAnim](FunctionstartParamAnim)  
[startAnim](FunctionstartAnim)  
[getState](FunctiongetState)  
[setState](FunctionsetState)

  
**???** *"WinMain.cpp"*  

These look like variables.  
HW2Map  
[UseSpecialWeaponsInNormalAttack](UseSpecialWeaponsInNormalAttack)  
Scuttle  
Lights  
Sensors  
Targeting  
Steering  
[HyperspaceInhibitor](HyperspaceInhibitor)  
[DefenseFieldShield](DefenseFieldShield)  
Retire  
[HyperspaceViaGate](HyperspaceViaGate)  
[FormHyperspaceGate](FormHyperspaceGate)  
Hyperspace  
Stop  
Builder  
[AcceptDocking](AcceptDocking)  
Dock  
Cloak  
Repair  
Guard  
Attack  
Move

  
**??? Mission level** *???*  

**Functions**  
[postLevelComplete](FunctionpostLevelComplete)  
[loadNIS](FunctionloadNIS)  
[playNIS](FunctionplayNIS)  
[playAnimaticNis](FunctionplayAnimaticNis)  
[playAnimatic](FunctionplayAnimatic)  
[ZoomOut](FunctionZoomOut)  
[ZoomIn](FunctionZoomIn)  
[FadeOut](FunctionFadeOut)  
[FadeIn](FunctionFadeIn)  
[HyperspaceOut](FunctionHyperspaceOut)  
[HyperspaceIn](FunctionHyperspaceIn)  
[NISDirect](FunctionNISDirect)  
[GetRuleFile](FunctionGetRuleFile)

  
**luauserinterface** *???* (Autoexec, UI, Gamerule)  

**Functions**  
[UI\_AddToEventScreen](FunctionUI_AddToEventScreen)  
[UI\_ClearEventScreen](FunctionUI_ClearEventScreen)  
[UI\_IsNamedElementVisible](FunctionUI_IsNamedElementVisible)  
[UI\_IsScreenActive](FunctionUI_IsScreenActive)  
[UI\_PlaySound](FunctionUI_PlaySound)  
[UI\_ScreenIsActive](FunctionUI_ScreenIsActive)  
[UI\_SetElementPosition](FunctionUI_SetElementPosition)  
[UI\_SetElementSize](FunctionUI_SetElementSize)  
[UI\_GetScreenID](FunctionUI_GetScreenID)  
[UI\_GetCurrentScreenID](FunctionUI_GetCurrentScreenID)  
[UI\_SetPreviousScreen](FunctionUI_SetPreviousScreen)  
[UI\_SetNextScreen](FunctionUI_SetNextScreen)  
[UI\_PreviousScreen](FunctionUI_PreviousScreen)  
[UI\_NextScreen](FunctionUI_NextScreen)  
[UI\_DialogCancelID](FunctionUI_DialogCancelID)  
[UI\_DialogAcceptID](FunctionUI_DialogAcceptID)  
[UI\_DialogAccept](FunctionUI_DialogAccept)  
[UI\_DialogCancel](FunctionUI_DialogCancel)  
[UI\_ShowDialog](FunctionUI_ShowDialog)  
[UI\_PopState](FunctionUI_PopState)  
[UI\_PushState](FunctionUI_PushState)  
[UI\_SetInterfaceVisible](FunctionUI_SetInterfaceVisible)  
[UI\_SetInterfaceEnabled](FunctionUI_SetInterfaceEnabled)  
[UI\_SetScreenVisible](FunctionUI_SetScreenVisible)  
[UI\_SetScreenEnabled](FunctionUI_SetScreenEnabled)  
[UI\_SetButtonPressed](FunctionUI_SetButtonPressed)  
[UI\_StopFlashButton](FunctionUI_StopFlashButton)  
[UI\_FlashButton](FunctionUI_FlashButton)  
[UI\_ExitApp](FunctionUI_ExitApp)  
[UI\_GiveFocus](FunctionUI_GiveFocus)  
[UI\_SetElementVisible](FunctionUI_SetElementVisible)  
[UI\_SetElementEnabled](FunctionUI_SetElementEnabled)  
[UI\_ReloadCurrentScreen](FunctionUI_ReloadCurrentScreen)  
[UI\_ReloadScreen](FunctionUI_ReloadScreen)  
[UI\_ReloadAllScreens](FunctionUI_ReloadAllScreens)  
[UI\_SetLabelTextHotkey](FunctionUI_SetLabelTextHotkey)  
[UI\_SetTextLabelText](FunctionUI_SetTextLabelText)  
[UI\_SetButtonTextHotkey](FunctionUI_SetButtonTextHotkey)  
[UI\_ToggleScreenElement](FunctionUI_ToggleScreenElement)  
[UI\_ToggleScreen](FunctionUI_ToggleScreen)  
[UI\_HideScreen](FunctionUI_HideScreen)  
[UI\_ShowScreen](FunctionUI_ShowScreen)

  
**??? LuaRuleSystem** *???* (Autoexec, UI, Gamerule)  

**Functions**  
[Rule\_Exists](FunctionRule_Exists)  
[Rule\_AddInterval](FunctionRule_AddInterval)  
[Rule\_Remove](FunctionRule_Remove)  
[Rule\_Add](FunctionRule_Add)

  
**??? ScarEventSystem** *???* (Gamerule)  

**Functions**  
[Event\_Stop](FunctionEvent_Stop)  
[Event\_IsDone](FunctionEvent_IsDone)  
[Event\_Start](FunctionEvent_Start)

  
**luacamera** *"LuaCamera.cpp"* (Autoexec, Gamerule)  

**Functions**  
[Camera\_AllowControl](FunctionCamera_AllowControl)  
[Camera\_FocusVolumeKeepingEyePosition](FunctionCamera_FocusVolumeKeepingEyePosition)  

"could not find volume (%s)"  

[Camera\_AltFocusWithVolume](FunctionCamera_AltFocusWithVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[Camera\_AltFocus](FunctionCamera_AltFocus)  
[Camera\_GetLastZoomAmount](FunctionCamera_GetLastZoomAmount)  
[Camera\_Interpolate](FunctionCamera_Interpolate)  
[Camera\_ZoomClose](FunctionCamera_ZoomClose)  
[Camera\_GetDistanceToSobGroup](FunctionCamera_GetDistanceToSobGroup)  

"could not find sobgroup (%s)"  

[Camera\_IsFocused](FunctionCamera_IsFocused)  
[Camera\_PlayerHasFocused](FunctionCamera_PlayerHasFocused)  

"could not find sobgroup (%s)"  

[Camera\_ResetFocused](FunctionCamera_ResetFocused)  
[Camera\_UsePanning](FunctionCamera_UsePanning)  
[Camera\_PlayerHasPanned](FunctionCamera_PlayerHasPanned)  
[Camera\_ResetPanned](FunctionCamera_ResetPanned)  
[Camera\_PlayerHasRotated](FunctionCamera_PlayerHasRotated)  
[Camera\_ResetRotated](FunctionCamera_ResetRotated)  
[Camera\_UseCameraPoint](FunctionCamera_UseCameraPoint)  

"Invalid name here"  

[Camera\_SetLetterboxStateNoUI](FunctionCamera_SetLetterboxStateNoUI)  
[Camera\_SetLetterboxState](FunctionCamera_SetLetterboxState)  
[Camera\_FocusRestore](FunctionCamera_FocusRestore)  
[Camera\_FocusSave](FunctionCamera_FocusSave)  
[Camera\_FocusCancel](FunctionCamera_FocusCancel)  
[Camera\_FocusVolumeWithBuffer](FunctionCamera_FocusVolumeWithBuffer)  

"Invalid distance: %.3f"  
"Invalid Time value %f:"  
"could not find volume (%s)"  

[Camera\_FocusVolume](FunctionCamera_FocusVolume)  

"Obsolete use Camera\_FocusVolumeWithBuffer"  

[Camera\_FocusSobGroupWithBuffer](FunctionCamera_FocusSobGroupWithBuffer)  

"Invalid Distance:%.3f"  
"Invalid Time value %f:"  
"could not find sobgroup (%s)"  

[Camera\_FocusSobGroup](FunctionCamera_FocusSobGroup)

  
**luauniverse** *"LuaUniverse.cpp"* (Gamerule, Autoexec)  

**Functions**  
[Universe\_ClipToWorldBounds](FunctionUniverse_ClipToWorldBounds)  
[Universe\_GetWorldBounds](FunctionUniverse_GetWorldBounds)  
[Volume\_Delete](FunctionVolume_Delete)  
[Volume\_AddCube](FunctionVolume_AddCube)  
[Volume\_AddSphere](FunctionVolume_AddSphere)  
[SetStartFleetSuffix](FunctionSetStartFleetSuffix)  
[Preload\_Ship](FunctionPreload_Ship)  
[GetMultiplierForExtraRU](FunctionGetMultiplierForExtraRU)  
[GetMultiplierForExtraShips](FunctionGetMultiplierForExtraShips)  
[GetActualPlayerFleetExtraRU](FunctionGetActualPlayerFleetExtraRU)  
[GetActualPlayerFleetSizeInRU](FunctionGetActualPlayerFleetSizeInRU)  
[GetReactiveFleetExtraRU](FunctionGetReactiveFleetExtraRU)  
[GetReactiveFleetSizeInRU](FunctionGetReactiveFleetSizeInRU)  
[GetSubSystemId](FunctionGetSubSystemId)  
[GetShipId](FunctionGetShipId)  
[GetResearchId](FunctionGetResearchId)  
[RandomIntMax](FunctionRandomIntMax)  
[EventPointer\_Remove](FunctionEventPointer_Remove)  
[EventPointer\_AddSubSystemFromSobGroup](FunctionEventPointer_AddSubSystemFromSobGroup)  

"could not find subsystem (%s) on sobgroup (%s)"  
"could not find sobgroup (%s)"  

[EventPointer\_AddSobGroup](FunctionEventPointer_AddSobGroup)  

"sobgroup is empty (%s)"  
"could not find sobgroup (%s)"  

[EventPointer\_AddVolume](FunctionEventPointer_AddVolume)  

"invalid radius (%d)"  
"could not find volume (%s)"  

[FOW\_ForceUpdate](FunctionFOW_ForceUpdate)  
[Wait\_End](FunctionWait_End)  
[Wait\_Start](FunctionWait_Start)  
[BreakAlliance](FunctionBreakAlliance)  
[SetAlliance](FunctionSetAlliance)  

"Invalid player id, player0:%d, player1:%d"  

[AreAllied](FunctionAreAllied)  

"Invalid player id, player0:%d, player1:%d"  

[Universe\_AllowClicks](FunctionUniverse_AllowClicks)  
[Universe\_GetCurrentMoveHeight](FunctionUniverse_GetCurrentMoveHeight)  
[Universe\_MoveRestrictToVolume](FunctionUniverse_MoveRestrictToVolume)  
[Universe\_AllowSelect](FunctionUniverse_AllowSelect)  
[Universe\_IsPiePlateActive](FunctionUniverse_IsPiePlateActive)  
[Universe\_EnableCmd](FunctionUniverse_EnableCmd)  

"Cannot disable [CancelCommand](CancelCommand)"  

[Universe\_Fade](FunctionUniverse_Fade)  
[Universe\_FadeNebula](FunctionUniverse_FadeNebula)  

"could not find nebula (%s)"  

[Universe\_AllowPlayerOrders](FunctionUniverse_AllowPlayerOrders)  
[Universe\_NebulaDelete](FunctionUniverse_NebulaDelete)  
[Universe\_EnableSkip](FunctionUniverse_EnableSkip)  
[Universe\_SetAvoidance](FunctionUniverse_SetAvoidance)  
[Universe\_SlowDown](FunctionUniverse_SlowDown)  
[Universe\_Pause](FunctionUniverse_Pause)  
[Universe\_PlayerCount](FunctionUniverse_PlayerCount)  
[Universe\_CurrentPlayer](FunctionUniverse_CurrentPlayer)  
[Universe\_GameTime](FunctionUniverse_GameTime)  
[Universe\_LockXZ](FunctionUniverse_LockXZ)  

"could not find volume (%s)"  

[MUI\_TempWaypointCommand](FunctionMUI_TempWaypointCommand)  
[MUI\_ScuttleCommand](FunctionMUI_ScuttleCommand)  
[MUI\_DeployMinesCommand](FunctionMUI_DeployMinesCommand)  
[MUI\_SensorPingCommand](FunctionMUI_SensorPingCommand)  
[MUI\_CaptureCommand](FunctionMUI_CaptureCommand)  
[MUI\_CloakCommand](FunctionMUI_CloakCommand)  
[MUI\_DefenseFieldCommand](FunctionMUI_DefenseFieldCommand)  
[MUI\_MilitaryCommand](FunctionMUI_MilitaryCommand)  
[MUI\_MoveAttackCommand](FunctionMUI_MoveAttackCommand)  
[MUI\_DropMinesCommand](FunctionMUI_DropMinesCommand)  
[MUI\_RetireCommand](FunctionMUI_RetireCommand)  
[MUI\_SetRallyObject](FunctionMUI_SetRallyObject)  
[MUI\_SetRallyPoint](FunctionMUI_SetRallyPoint)  
[MUI\_SpecialAttackCommand](FunctionMUI_SpecialAttackCommand)  
[MUI\_RepairCommand](FunctionMUI_RepairCommand)  
[MUI\_HyperspaceCommand](FunctionMUI_HyperspaceCommand)  
[MUI\_FocusHomeCommand](FunctionMUI_FocusHomeCommand)  
[MUI\_SelectAllVisibleCommand](FunctionMUI_SelectAllVisibleCommand)  
[MUI\_OrderFeedbackCommand](FunctionMUI_OrderFeedbackCommand)  
[MUI\_SensorsManagerToggleCommand](FunctionMUI_SensorsManagerToggleCommand)  
[MUI\_ZoomCommand](FunctionMUI_ZoomCommand)  
[MUI\_FocusModifierCommand](FunctionMUI_FocusModifierCommand)  
[MUI\_ControlModifierCommand](FunctionMUI_ControlModifierCommand)  
[MUI\_ShiftModifierCommand](FunctionMUI_ShiftModifierCommand)  
[MUI\_HarvestCommand](FunctionMUI_HarvestCommand)  
[MUI\_ParadeCommand](FunctionMUI_ParadeCommand)  
[MUI\_GuardCommand](FunctionMUI_GuardCommand)  
[MUI\_DockCommand](FunctionMUI_DockCommand)  
[MUI\_TacticalOverlayToggleCommand](FunctionMUI_TacticalOverlayToggleCommand)  
[MUI\_SetSelectionCommand](FunctionMUI_SetSelectionCommand)  
[MUI\_SelectGroupCommand](FunctionMUI_SelectGroupCommand)  
[MUI\_CreateGroupCommand](FunctionMUI_CreateGroupCommand)  
[MUI\_StopCommand](FunctionMUI_StopCommand)  
[MUI\_MoveCommand](FunctionMUI_MoveCommand)  
[MUI\_AttackCommand](FunctionMUI_AttackCommand)  
[MUI\_PreviousFocusCommand](FunctionMUI_PreviousFocusCommand)  
[MUI\_NextFocusCommand](FunctionMUI_NextFocusCommand)  
[MUI\_FocusCommand](FunctionMUI_FocusCommand)  
[MUI\_DeleteCommand](FunctionMUI_DeleteCommand)  
[MUI\_WaypointModeCommand](FunctionMUI_WaypointModeCommand)  
[MUI\_WaypointCommand](FunctionMUI_WaypointCommand)  
[MUI\_CancelCommand](FunctionMUI_CancelCommand)

  
**luaplayer** *"LuaPlayer.cpp"* (Gamerule)  

**Functions**  
[Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping](FunctionPlayer_GetNumberOfSquadronsOfTypeAwakeOrSleeping)  

"could not get player %d"  

[Player\_AllowDockFromUIOverride](FunctionPlayer_AllowDockFromUIOverride)  

"unable to find player %d"  

[Player\_GetName](FunctionPlayer_GetName)  
[Player\_GetRace](FunctionPlayer_GetRace)  

"could not get player %d"  

[Player\_GetRU](FunctionPlayer_GetRU)  

"could not find player (%d)"  

[Player\_HasQueuedBuild](FunctionPlayer_HasQueuedBuild)  

"unable to find player %d"  
"could not identify ship (%s)"  

[Player\_HasQueuedResearch](FunctionPlayer_HasQueuedResearch)  

"could not find player %d"  

[Player\_GrantAllResearch](FunctionPlayer_GrantAllResearch)  

"unable to find player %d"  

[Player\_InstantlyGatherAllResources](FunctionPlayer_InstantlyGatherAllResources)  

"could not get player %d"  

[Player\_NumberOfAwakeShips](FunctionPlayer_NumberOfAwakeShips)  

"could not get player %d"  

[Player\_InstantDockAndParade](FunctionPlayer_InstantDockAndParade)  

"could not find any ships in (%s)"  
"sob group was empty (%s)"  
"could not find sobgroup (%s)"  
"could not get player %d"  

[Player\_ShareVision](FunctionPlayer_ShareVision)  

"no player with index %d"  

[Player\_SetPlayerName](FunctionPlayer_SetPlayerName)  

"unable to find player %d"  

[Player\_FillSobGroupInVolume](FunctionPlayer_FillSobGroupInVolume)  

"could not find volume (%s)"  
"unable to find player %d"  
"could not find sobgroup (%s)"  

[Player\_SetBadgeTexture](FunctionPlayer_SetBadgeTexture)  

"unable to find player %d"  

[Player\_SetTeamColours](FunctionPlayer_SetTeamColours)  

"unable to find player %d"  

[Player\_FillProximitySobGroup](FunctionPlayer_FillProximitySobGroup)  

"could not find player (%d)"  
"could not find sobgroup (%s)"  

[Player\_IsShipInVolume](FunctionPlayer_IsShipInVolume)  

"could not find volume (%s)"  
"could not find player (%d)"  

[Player\_GetShipsByType](FunctionPlayer_GetShipsByType)  

"unable to find player %d"  

[Player\_FillShipsByType](FunctionPlayer_FillShipsByType)  

"unable to find player %d"  
"could not find sobgroup (%s)"  

[Player\_SetDefaultShipTactic](FunctionPlayer_SetDefaultShipTactic)  

"unable to find player %d"  

[Player\_HasShipWithBuildQueue](FunctionPlayer_HasShipWithBuildQueue)  

"unable to find player %d"  

[Player\_Kill](FunctionPlayer_Kill)  

"unable to find player %d"  

[Player\_IsAlive](FunctionPlayer_IsAlive)  

"unable to find player %d"  

[Player\_SetBounty](FunctionPlayer_SetBounty)  
[Player\_SetRU](FunctionPlayer_SetRU)  

"could not find player (%d)"  

[Player\_UnrestrictBuildOption](FunctionPlayer_UnrestrictBuildOption)  

"unable to unrestrict (%s)"  
"unable to find player %d"  

[Player\_RestrictBuildOption](FunctionPlayer_RestrictBuildOption)  

"unable to restrict (%s)"  
"unable to find player %d"  

[Player\_GrantResearchOption](FunctionPlayer_GrantResearchOption)  

"unable to grant (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

[Player\_UnrestrictResearchOption](FunctionPlayer_UnrestrictResearchOption)  

"unable to unrestrict (%s)"  
"could not find research to unrestrict (%s)"  
"unable to find player %d"  

[Player\_RestrictResearchOption](FunctionPlayer_RestrictResearchOption)  

"unable to restrict (%s)"  
"could not find research to restrict (%s)"  
"unable to find player %d"  

[Player\_HasResearch](FunctionPlayer_HasResearch)  

"could not find player %d"  

[Player\_CanResearch](FunctionPlayer_CanResearch)  

"could not find player %d"  

[Player\_CancelResearch](FunctionPlayer_CancelResearch)  

"unable to cancel (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

[Player\_Research](FunctionPlayer_Research)  

"unable to start (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

**Variables**  
[AggressiveTactics](AggressiveTactics)  
[PassiveTactics](PassiveTactics)  
[DefensiveTactics](DefensiveTactics)

  
**??? Scar** *"Scar.cpp"*  

**Functions**  
[OnInit](FunctionOnInit)  
[OnStartOrLoad](FunctionOnStartOrLoad)  
[UI\_UnBindKeyEvent](FunctionUI_UnBindKeyEvent)  
[UI\_BindKeyEvent](FunctionUI_BindKeyEvent)

  
**luafx** *"LuaFX.cpp"* (Gamerule)  

**Functions**  
[FX\_Lights](FunctionFX_Lights)  
[FX\_StopEvent](FunctionFX_StopEvent)  

"could not find sobgroup (%s)"  

[FX\_StartEvent](FunctionFX_StartEvent)  

"could not find sobgroup (%s)"  

[FX\_DestroyEffectOnBackground](FunctionFX_DestroyEffectOnBackground)  
[FX\_StopEffectOnBackground](FunctionFX_StopEffectOnBackground)  
[FX\_PlayEffectOnBackgroundVolume](FunctionFX_PlayEffectOnBackgroundVolume)  

"could not find object to spawn effect from (%s)"  

[FX\_PlayEffectOnBackground](FunctionFX_PlayEffectOnBackground)  
[FX\_FlushLod](FunctionFX_FlushLod)  
[FX\_Flush](FunctionFX_Flush)  
[FX\_StopEffect](FunctionFX_StopEffect)  
[FX\_PlayEffectBetweenPoints](FunctionFX_PlayEffectBetweenPoints)  

"could not spawn effect (%s)"  
"could not find object to spawn effect to (%s)"  
"could not find object to spawn effect from (%s)"  

[FX\_PlayEffect](FunctionFX_PlayEffect)  

"could not find object to spawn effect from (%s)"  
"could not spawn effect (%s)"

  
**luashadow** *"LuaShadow.cpp"* (Gamerule)  

**Functions**  
[setLevelShadowColour](FunctionsetLevelShadowColour)

  
**luasound** *"LuaSound.cpp"* (Gamerule, Level)  

**Functions**  
[Sound\_SFXPlay3D](FunctionSound_SFXPlay3D)  

"could not find volume (%s)"  

[Sound\_SFXPlay3DPos](FunctionSound_SFXPlay3DPos)  
[Sound\_SetMuteActor](FunctionSound_SetMuteActor)  
[Sound\_ExitIntelEvent](FunctionSound_ExitIntelEvent)  
[Sound\_EnterIntelEvent](FunctionSound_EnterIntelEvent)  
[Sound\_EnableAllSpeech](FunctionSound_EnableAllSpeech)  
[Sound\_StingerPlay](FunctionSound_StingerPlay)  
[Sound\_MusicPlayType](FunctionSound_MusicPlayType)  
[Sound\_MusicPlay](FunctionSound_MusicPlay)  
[Sound\_SpeechSubtitlePath](FunctionSound_SpeechSubtitlePath)  
[Sound\_SpeechPlay](FunctionSound_SpeechPlay)  
[setDefaultMusic](FunctionsetDefaultMusic)  
[setMusicPath](FunctionsetMusicPath)  
**Variables**  
MUS\_Stinger  
MUS\_Battle  
MUS\_Staging  
MUS\_Ambient

  
**luafog** *"LuaFog.cpp"* (Level)  

**Functions**  
[fogAddInterpolator](FunctionfogAddInterpolator)  
[fogSetType](FunctionfogSetType)  
[fogSetColour](FunctionfogSetColour)  
[fogSetDensity](FunctionfogSetDensity)  
[fogSetEnd](FunctionfogSetEnd)  
[fogSetStart](FunctionfogSetStart)  
[fogSetActive](FunctionfogSetActive)

  
**lualight** *"LuaLight.cpp"* (Gamerule, Level)  

**Functions**  
[setUseLighting](FunctionsetUseLighting)  
[setGlareIntensity](FunctionsetGlareIntensity)  
[setLightSpecular](FunctionsetLightSpecular)  
[setLightColour](FunctionsetLightColour)  
[createAmbientLight](FunctioncreateAmbientLight)  
[createDirLight](FunctioncreateDirLight)

  
**???** *???* (Autoexec, UI)  

**Functions**  
[dr\_clear](Functiondr_clear)  
[dr\_setautoclear](Functiondr_setautoclear)  
[dr\_text2d](Functiondr_text2d)  
[dr\_setdisplay](Functiondr_setdisplay)

  
**luaATI** *"LuaATI.cpp"* (Gamerule)  

**Functions**  
[ATI\_Clear](FunctionATI_Clear)  
[ATI\_Display3D](FunctionATI_Display3D)  
[ATI\_Display2D](FunctionATI_Display2D)  
[ATI\_AddGraphic3D](FunctionATI_AddGraphic3D)  
[ATI\_AddGraphic2D](FunctionATI_AddGraphic2D)  
[ATI\_AddScale](FunctionATI_AddScale)  
[ATI\_AddPosition](FunctionATI_AddPosition)  
[ATI\_AddWString](FunctionATI_AddWString)  
[ATI\_AddString](FunctionATI_AddString)  
[ATI\_AddColour](FunctionATI_AddColour)  
[ATI\_AddFloat](FunctionATI_AddFloat)  
[ATI\_CreateParameters](FunctionATI_CreateParameters)  
[ATI\_LoadTemplates](FunctionATI_LoadTemplates)

  
**luahyperspace** *"LuaHyperspace.cpp"* (Gamerule)  

**Functions**  
[Hyperspace\_SetStateForVolume](FunctionHyperspace_SetStateForVolume)  

"could not find volume (%s)"  

[Hyperspace\_SetStateForPlayer](FunctionHyperspace_SetStateForPlayer)

  
**luaping** *"LuaPing.cpp"* (Gamerule)  

**Functions**  
[Ping\_AddDescription](FunctionPing_AddDescription)  

"invalid [PingID](PingID)"  

[Ping\_LabelVisible](FunctionPing_LabelVisible)  

"invalid [PingID](PingID)"  

[Ping\_Remove](FunctionPing_Remove)  

"invalid [PingID](PingID)"  

[Ping\_AddSobGroup](FunctionPing_AddSobGroup)  

"could not find sobgroup (%s)"  

[Ping\_AddPoint](FunctionPing_AddPoint)  

"could not find volume (%s)"

  
  
**luasensor** *"LuaSensor.cpp"* (Gamerule)  

**Functions**  
[Sensors\_EnableToggle](FunctionSensors_EnableToggle)  
[Sensors\_FlashWorldPlane](FunctionSensors_FlashWorldPlane)  
[Sensors\_EnableCameraZoom](FunctionSensors_EnableCameraZoom)  
[Sensors\_SetZoomOutDistance](FunctionSensors_SetZoomOutDistance)  
[Sensors\_SetCameraMinMax](FunctionSensors_SetCameraMinMax)  
[Sensors\_Switch](FunctionSensors_Switch)  
[Sensors\_ManagerIsUp](FunctionSensors_ManagerIsUp)  
[Sensors\_Toggle](FunctionSensors_Toggle)  

  
**luateamactions** *"LuaSobGroupActions.cpp"* (Gamerule)  

**Functions**  
[ShipHoldLaunch](FunctionShipHoldLaunch) this is not a function but a setting for the SobGroup\_SetAutoLaunch function  
[ShipHoldStayDockedAlways](FunctionShipHoldStayDockedAlways) same remark  
[ShipHoldStayDockedUpToLimit](FunctionShipHoldStayDockedUpToLimit) same remark  
[SobGroup\_AbilityActivate](FunctionSobGroup_AbilityActivate)  

"could not find sobgroup (%s)"  

[SobGroup\_AllowPassiveActionsAlways](FunctionSobGroup_AllowPassiveActionsAlways)  

"could not find sobgroup (%s)"  

[SobGroup\_Attack](FunctionSobGroup_Attack)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup\_AttackPlayer](FunctionSobGroup_AttackPlayer)  

"could not find player (%d)"  
"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup\_AttackSobGroupHardPoint](FunctionSobGroup_AttackSobGroupHardPoint)  

"could not find sobgroup (%s)"  

[SobGroup\_AutoEngineGlow](FunctionSobGroup_AutoEngineGlow)  

"could not find sobgroup (%s)"  

[SobGroup\_AvoidanceIgnore](FunctionSobGroup_AvoidanceIgnore)  

"could not find sobgroup (%s)"  

[SobGroup\_CaptureSobGroup](FunctionSobGroup_CaptureSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_ChangePower](FunctionSobGroup_ChangePower)  

"could not find sobgroup (%s)"  

[SobGroup\_Clear](FunctionSobGroup_Clear)  

"could not find sobgroup (%s)"  

[SobGroup\_Create](FunctionSobGroup_Create)  
[SobGroup\_CreateShip](FunctionSobGroup_CreateShip)  

"could not create a ship in sobgroup (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_CreateSubSystem](FunctionSobGroup_CreateSubSystem)  

"either Ship doesn't have slots, slots are full, or trying to build a Race Specific subsystem"  
"could not create Subsystem (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_DeployMines](FunctionSobGroup_DeployMines)  

"no mine layer squadrons in group (%s)"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_DeSelectAll](FunctionSobGroup_DeSelectAll)  
[SobGroup\_Despawn](FunctionSobGroup_Despawn)  

"could not find sobgroup (%s)"  

[SobGroup\_DockSobGroup](FunctionSobGroup_DockSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_DockSobGroupInstant](FunctionSobGroup_DockSobGroupInstant)  

"could not find sobgroup (%s)"  

[SobGroup\_DockSobGroupInstant](FunctionSobGroup_DockSobGroupInstant)  
[SobGroup\_DoDamageProximitySobGroup](FunctionSobGroup_DoDamageProximitySobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_EnterHyperSpace](FunctionSobGroup_EnterHyperSpace)  

"could not find sobgroup (%s)"  

[SobGroup\_ExitHyperSpace](FunctionSobGroup_ExitHyperSpace)  

"Trying to bring squad "%s" in Sob Group "%s" out of hyperspace but it's not in hyperspace"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_ExitHyperSpaceSobGroup](FunctionSobGroup_ExitHyperSpaceSobGroup)  

"Trying to bring squad "%s" in Sob Group "%s" out of hyperspace but it's not in hyperspace"  
"could not find sobgroup (%s)"  

[SobGroup\_FillBattleScar](FunctionSobGroup_FillBattleScar)  

"could not find sobgroup (%s)"  

[SobGroup\_FillBattleScar\_Debug](FunctionSobGroup_FillBattleScar_Debug)  
[SobGroup\_FillCompare](FunctionSobGroup_FillCompare)  

"could not find sobgroup (%s)"  

[SobGroup\_FillShipsByType](FunctionSobGroup_FillShipsByType)  

"could not find sobgroup (%s)"  

[SobGroup\_FillSubstract](FunctionSobGroup_FillSubstract)  

"could not find sobgroup (%s)"  

[SobGroup\_FillUnion](FunctionSobGroup_FillUnion)  

"could not find sobgroup (%s)"  

[SobGroup\_FollowPath](FunctionSobGroup_FollowPath)  

"could not find AI path (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_ForceStayDockedIfDocking](FunctionSobGroup_ForceStayDockedIfDocking)  

"could not find sobgroup (%s)"  

[SobGroup\_FormHyperSpaceGate](FunctionSobGroup_FormHyperspaceGate)  

"could not find sobgroup (%s)"  

[SobGroup\_FormStrikeGroup](FunctionSobGroup_FormStrikeGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_GetHardPointHealth](FunctionSobGroup_GetHardPointHealth)  

"could not find sobgroup (%s)"  

[SobGroup\_GuardSobGroup](FunctionSobGroup_GuardSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_InWorldBound](FunctionSobGroup_InWorldBound)  
[SobGroup\_IsSelectable](FunctionSobGroup_IsSelectable)  
[SobGroup\_Kamikaze](FunctionSobGroup_Kamikaze)  

"could not find sobgroup (%s)"  

[SobGroup\_Launch](FunctionSobGroup_Launch)  

"could not find sobgroup (%s)"  

[SobGroup\_LoadPersistantData](FunctionSobGroup_LoadPersistantData)  
[SobGroup\_MakeSelectable](FunctionSobGroup_MakeSelectable)  

"could not find sobgroup (%s)"  

[SobGroup\_MakeUntargeted](FunctionSobGroup_MakeUntargeted)  
[SobGroup\_ManualEngineGlow](FunctionSobGroup_ManualEngineGlow)  

"could not find sobgroup (%s)"  

[SobGroup\_Move](FunctionSobGroup_Move)  

"could not find sobgroup (%s)"  
"could not find object to move to (%s)"  
"bad player index %d"  

[SobGroup\_MoveToSobGroup](FunctionSobGroup_MoveToSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_OwnedBy](FunctionSobGroup_OwnedBy)  

"could not find sobgroup (%s)"  

[SobGroup\_ParadeSobGroup](FunctionSobGroup_ParadeSobGroup)  
[SobGroup\_RemoveType](FunctionSobGroup_RemoveType)  

"could not find sobgroup (%s)"  

[SobGroup\_RepairSobGroup](FunctionSobGroup_RepairSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_ResetAvoidanceIgnore](FunctionSobGroup_ResetAvoidanceIgnore)  

"could not find sobgroup (%s)"  

[SobGroup\_Resource](FunctionSobGroup_Resource)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup\_RestrictBuildOption](FunctionSobGroup_RestrictBuildOption)  

"could not find sobgroup (%s)"  

[SobGroup\_SalvageSobGroup](FunctionSobGroup_SalvageSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_SelectSobGroup](FunctionSobGroup_SelectSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_SetAsDeployed](FunctionSobGroup_SetAsDeployed)  

"could not find sobgroup (%s)"  

[SobGroup\_SetAutoLaunch](FunctionSobGroup_SetAutoLaunch)  

"could not find sobgroup (%s)"  

[SobGroup\_SetBuildSpeedMultiplier](FunctionSobGroup_SetBuildSpeedMultiplier)  

"could not find sobgroup (%s)"  

[SobGroup\_SetCaptureAlwaysDisables](FunctionSobGroup_SetCaptureAlwaysDisables)  

"could not find sobgroup (%s)"  

[SobGroup\_SetCaptureState](FunctionSobGroup_SetCaptureState)  

"could not find sobgroup (%s)"  
"bad capture state %d"  

[SobGroup\_SetDisplayedRestrictedModuleSlot](FunctionSobGroup_SetDisplayedRestrictedModuleSlot)  

"could not find sobgroup (%s)"  

[SobGroup\_SetFiredAtSobGroup](FunctionSobGroup_SetFiredAtSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_SetHardPointHealth](FunctionSobGroup_SetHardPointHealth)  

"new health value (%f) is wrong, should be between 0 and 1"  
"could not find sobgroup (%s)"  

[SobGroup\_SetHealth](FunctionSobGroup_SetHealth)  

"could not find sobgroup (%s)"  

[SobGroup\_SetInvulnerability](FunctionSobGroup_SetInvulnerability)  

"could not find sobgroup (%s)"  

[SobGroup\_SetInvulnerabilityOfHardPoint](FunctionSobGroup_SetInvulnerabilityOfHardPoint)  

"could not find sobgroup (%s)"  

[SobGroup\_SetMadState](FunctionSobGroup_SetMadState)  

"could not find sobgroup (%s)"  

[SobGroup\_SetSwitchOwnerFlag](FunctionSobGroup_SetSwitchOwnerFlag)  

"could not find sobgroup (%s)"  

[SobGroup\_SetTactics](FunctionSobGroup_SetTactics)  

"could not find sobgroup (%s)"  
"illegal tactics value (%d)"  

[SobGroup\_SetTeamColours](FunctionSobGroup_SetTeamColours)  

"could not find sobgroup (%s)"  

[SobGroup\_SobGroupAdd](FunctionSobGroup_SobGroupAdd)  

"could not find sobgroup (%s)"  

[SobGroup\_Spawn](FunctionSobGroup_Spawn)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_SpawnNewShipInSobGroup](FunctionSobGroup_SpawnNewShipInSobGroup)  

"failed to create a squadron of (%s)"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_Stop](FunctionSobGroup_Stop)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup\_SwitchOwner](FunctionSobGroup_SwitchOwner)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup\_TakeDamage](FunctionSobGroup_TakeDamage)  
[SobGroup\_UnRestrictBuildOption](FunctionSobGroup_UnRestrictBuildOption)  

"could not find sobgroup (%s)"  

[SobGroup\_UseHyperspaceGate](FunctionSobGroup_UseHyperspaceGate)  

"could not find sobgroup (%s)"

  
  
**luateamquery** *"LuaSobGroupQuery.cpp"* (Gamerule)  

**Functions**  
[FOW\_RevealGroup](FunctionFOW_RevealGroup)  
[SobGroup\_AreAllInHyperspace](FunctionSobGroup_AreAllInHyperspace)  

"could not find sobgroup (%s)"  

[SobGroup\_AreAllInRealSpace](FunctionSobGroup_AreAllInRealSpace)  

"could not find sobgroup (%s)"  

[SobGroup\_AreAnyFromTheseAttackFamilies](FunctionSobGroup_AreAnyFromTheseAttackFamilies)  

"could not find sobgroup (%s)"  

[SobGroup\_AreAnyOfTheseTypes](FunctionSobGroup_AreAnyOfTheseTypes)  

"could not find sobgroup (%s)"  

[SobGroup\_AreAnySquadronsInsideDustCloud](FunctionSobGroup_AreAnySquadronsInsideDustCloud)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup\_AreAnySquadronsInsideNebula](FunctionSobGroup_AreAnySquadronsInsideNebula)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup\_AreAnySquadronsOutsideDustCloud](FunctionSobGroup_AreAnySquadronsOutsideDustCloud)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup\_AreAnySquadronsOutsideNebula](FunctionSobGroup_AreAnySquadronsOutsideNebula)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup\_AssignedToGroup](FunctionSobGroup_AssignedToGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_CanDoAbility](FunctionSobGroup_CanDoAbility)  

"could not find sobgroup (%s)"  

[SobGroup\_Count](FunctionSobGroup_Count)  

"could not find sobgroup (%s)"  

[SobGroup\_CountByPlayer](FunctionSobGroup_CountByPlayer)  
[SobGroup\_Empty](FunctionSobGroup_Empty)  

"could not find sobgroup (%s)"  

[SobGroup\_FillProximitySobGroup](FunctionSobGroup_FillProximitySobGroup)  

"could not find sobgroup (%s)"  
"bad distance value %f, should be \>= 0"  

[SobGroup\_FillSobGroupInVolume](FunctionSobGroup_FillSobGroupInVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_GetActualSpeed](FunctionSobGroup_GetActualSpeed)  

"could not find sobgroup (%s)"  

[SobGroup\_GetAttackers](FunctionSobGroup_GetAttackers)  

"could not find sobgroup (%s)"  
"could not find sobgroup (%s), trying to create it"  

[SobGroup\_GetPosition](FunctionSobGroup_GetPosition)  
[SobGroup\_GetSobGroupBeingCapturedGroup](FunctionSobGroup_GetSobGroupBeingCapturedGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_GetSobGroupCapturingGroup](FunctionSobGroup_GetSobGroupCapturingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup\_GetSobGroupDockedWithGroup](FunctionSobGroup_GetSobGroupDockedWithGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_GetSobGroupRepairingGroup](FunctionSobGroup_GetSobGroupRepairingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup\_GetSobGroupSalvagingGroup](FunctionSobGroup_GetSobGroupSalvagingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup\_GetSpeed](FunctionSobGroup_GetSpeed)  

"could not find sobgroup (%s)"  

[SobGroup\_GetSquadronsInsideDustCloud](FunctionSobGroup_GetSquadronsInsideDustCloud)  

"could not find sobgroup (%s)"  
"could not find [DustCloud](DustCloud) (%s)"  

[SobGroup\_GetSquadronsInsideNebula](FunctionSobGroup_GetSquadronsInsideNebula)  

"could not find sobgroup (%s)"  
"could not find nebula (%s)"  

[SobGroup\_GetTactics](FunctionSobGroup_GetTactics)  

"could not find sobgroup (%s)"  

[SobGroup\_GroupInGroup](FunctionSobGroup_GroupInGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_HasFiredAtSobGroup](FunctionSobGroup_HasFiredAtSobGroup)  
[SobGroup\_HasUpgrade](FunctionSobGroup_HasUpgrade)  

"could not find sobgroup (%s)"  

[SobGroup\_Health](FunctionSobGroup_Health)  

"could not find sobgroup (%s)"  

[SobGroup\_HealthPercentage](FunctionSobGroup_HealthPercentage)  

"could not find sobgroup (%s)"  

[SobGroup\_InStrikeGroup](FunctionSobGroup_InStrikeGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_IsBuilding](FunctionSobGroup_IsBuilding)  

"could not find sobgroup (%s)"  

[SobGroup\_IsCloaked](FunctionSobGroup_IsCloaked)  
[SobGroup\_IsDocked](FunctionSobGroup_IsDocked)  

"could not find sobgroup (%s)"  

[SobGroup\_IsDockedSobGroup](FunctionSobGroup_IsDockedSobGroup)  
[SobGroup\_IsDoingAbility](FunctionSobGroup_IsDoingAbility)  

"could not find sobgroup (%s)"  

[SobGroup\_IsGateDeployed](FunctionSobGroup_IsGateDeployed)  

"could not find sobgroup (%s)"  

[SobGroup\_IsGuardingSobGroup](FunctionSobGroup_IsGuardingSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_IsInControlGroup](FunctionSobGroup_IsInControlGroup)  

"could not find sobgroup (%s)"  

[SobGroup\_IsInVolume](FunctionSobGroup_IsInVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup\_IsShipNearPoint](FunctionSobGroup_IsShipNearPoint)  
[SobGroup\_OnScreen](FunctionSobGroup_OnScreen)  

"could not find sobgroup (%s)"  

[SobGroup\_PlayerIsInSensorRange](FunctionSobGroup_PlayerIsInSensorRange)  
[SobGroup\_ResearchModuleExistOrSelected](FunctionSobGroup_ResearchModuleExistOrSelected)  
[SobGroup\_SalvagedByPlayer](FunctionSobGroup_SalvagedByPlayer)  

"could not find sobgroup (%s)"  

[SobGroup\_Selected](FunctionSobGroup_Selected)  

"could not find sobgroup (%s)"  

[SobGroup\_SetMaxSpeedMultiplier](FunctionSobGroup_SetMaxSpeedMultiplier)  
[SobGroup\_SetSpeed](FunctionSobGroup_SetSpeed)  

"bad speed (%f), should be \>= 0"  
"could not find sobgroup (%s)"  

[SobGroup\_SubSystemSelected](FunctionSobGroup_SubSystemSelected)  

"could not find sobgroup (%s)"  

[SobGroup\_Count](FunctionSobGroup_Count)  

"could not find sobgroup (%s)"

  
  
**luaobjectives** *"LuaObjectives.cpp"* (Gamerule)  

**Functions**  
[Objective\_Select](FunctionObjective_Select)  
[Objective\_AddDescription](FunctionObjective_AddDescription)  
[Objective\_SetState](FunctionObjective_SetState)  
[Objective\_GetState](FunctionObjective_GetState)  
[Objective\_Add](FunctionObjective_Add)

  
  
**luasubtitle** *"LuaSubtitle.cpp"* (Gamerule)  

**Functions**  
[Subtitle\_IsMessageDone](FunctionSubtitle_IsMessageDone)  
[Subtitle\_Message](FunctionSubtitle_Message)  
[Subtitle\_TimeCounterEnd](FunctionSubtitle_TimeCounterEnd)  
[Subtitle\_TimeCounter](FunctionSubtitle_TimeCounter)  
[LocationCard\_IsDone](FunctionLocationCard_IsDone)  
[Subtitle\_IsDone](FunctionSubtitle_IsDone)  
[LocationCard](FunctionLocationCard)  
[Subtitle\_Add](FunctionSubtitle_Add)

  
  
**luacampaign** *"LuaCampaign.cpp"* (Gamerule)  

**Functions**  
[Campaign\_QuickSaveNb](FunctionCampaign_QuickSaveNb)  
[Campaign\_QuickSave](FunctionCampaign_QuickSave)  

"Invalid Description"  

[setGameOver](FunctionsetGameOver)  
[setMissionComplete](FunctionsetMissionComplete)

  

-----

  

##### List of Library Files

  
*"AnimEventContainer.cpp"*  
*"AppInit.cpp"*  
*"AsctObjectLoad.cpp"*  
*"ATI.cpp"*  
*"AttackCommand.cpp"*  
*"AttackStyle.cpp"*  
*"BattleScarManager.cpp"*  
*"BattleScarPoint.cpp"*  
*"BattleScarTrail.cpp"*  
*"BTG.cpp"*  
*"BuildData.cpp"*  
*"BuildManager.cpp"*  
*"campaign.cpp"*  
*"Collision.cpp"*  
*"DecalRefMeshRegistry.cpp"*  
*"DirectConnectionScreen.cpp"*  
*"DockCommand.cpp"*  
*"DockQueue.cpp"*  
*"DogFightAttackStyle.cpp"*  
*"DustCloud.cpp"*  
*"EngineBurn.cpp"*  
*"EngineGlow.cpp"*  
*"EngineTrailSystem.cpp"*  
*"FamilyList.cpp"*  
*"FinalBuildMenu.cpp"*  
*"FlightManeuverManager.cpp"*  
*"Formation.cpp"*  
*"FormationLaunchCommand.cpp"*  
*"FormationPatternManager.cpp"*  
*"FXManager.cpp"*  
*"FXMemory.cpp"*  
*"GameMenu.cpp"*  
*"GameOptions.cpp"*  
*"GameRulesLibrary.cpp"*  
*"gameSettings.cpp"*  
*"Graphic.cpp"*  
*"HardPointStatic.cpp"*  
*"HW2CpuPlayer.cpp"*  
*"Hw2Identify.cpp"*  
*"HyperSpaceCommand.cpp"*  
*"HyperspaceManager.cpp"*  
*"ITweak.cpp"*  
*"LaunchCommand.cpp"*  
*"LevelManager.cpp"*  
*"LobbyScreen.cpp"*  
*"LuaATI.cpp"*  
*"LuaCamera.cpp"*  
*"LuaCampaign.cpp"*  
*"LuaLoadLevel.cpp"*  
*"LuaPing.cpp"*  
*"LuaPlayer.cpp"*  
*"LuaSobGroupActions.cpp"*  
*"LuaSobGroupQuery.cpp"*  
*"LuaSound.cpp"*  
*"LuaUniverse.cpp"*  
*"MADState.cpp"*  
*"MainUIRender.cpp"*  
*"MenuSupport.cpp"*  
*"Missile.cpp"*  
*"ModifierEffect.cpp"*  
*"ModifierMultiplier.cpp"*  
*"movie.cpp"*  
*"NewProfile.cpp"*  
*"NewUIScreen.cpp"*  
*"NISMotion.cpp"*  
*"ParadeCommand.cpp"*  
*"ParadeManager.cpp"*  
*"ParadeStaticData.cpp"*  
*"PersistantData.cpp"*  
*"Ping.cpp"*  
*"PlayerProfile.cpp"*  
*"QueueListBoxItem.cpp"*  
*"Race.cpp"*  
*"RallyParadeCommand.cpp"*  
*"ReactiveFleet.cpp"*  
*"recorder.cpp"*  
*"region.cpp"*  
*"RenderModelScars.cpp"*  
*"ResearchData.cpp"*  
*"ResearchManager.cpp"*  
*"SaveGameData.cpp"*  
*"savestream.cpp"*  
*"Scar.cpp"*  
*"scripting.cpp"*  
*"sctBasicGlobals.cpp"*  
*"sctMatVec.cpp"*  
*"SensorPingManager.cpp"*  
*"ship.cpp"*  
*"shipHold.cpp"*  
*"SobFactory.cpp"*  
*"sobstatic.cpp"*  
*"SoundEntity.cpp"*  
*"SoundEventHandler.cpp"*  
*"SoundManInit.cpp"*  
*"SoundParamManager.cpp"*  
*"SPMissionSelect.cpp"*  
*"Squadron.cpp"*  
*"StrikeGroup.cpp"*  
*"StrikeGroupFormationManager.cpp"*  
*"StyleSheet.cpp"*  
*"SubSystemType.cpp"*  
*"TacticalIcon.cpp"*  
*"TacticalOverlay.cpp"*  
*"Tactics.cpp"*  
*"TeamColour.cpp"*  
*"UIGraphic.cpp"*  
*"UnitCaps.cpp"*  
*"Universe.cpp"*  
*"Volume.cpp"*  
*"WeaponFire.cpp"*  
*"WeaponStatic.cpp"*  
*"WinMain.cpp"*  
  

-----

  

##### List of Namespaces

  
**??? LuaRuleSystem** *???* (Autoexec, UI, Gamerule)  
**??? MadState** *"MADState.cpp"*  
**??? Mission level** *???*  
**??? Scar** *"Scar.cpp"*  
**??? ScarEventSystem** *???* (Gamerule)  
**debugrender** *???* (Autoexec, UI)  
**luaappmainui** *???* (Autoexec, UI)  
**luaappmisc** *???* (Autoexec, UI)  
**luaATI** *"LuaATI.cpp"* (Gamerule)  
**luacamera** *"LuaCamera.cpp"* (Autoexec, Gamerule)  
**luacampaign** *"LuaCampaign.cpp"* (Gamerule)  
**luacpu** *???* (Gamerule)  
**luafog** *"LuaFog.cpp"* (Level)  
**luafx** *"LuaFX.cpp"* (Gamerule)  
**luagameio** *??? "MenuSupport.cpp"* (UI, Autoexec)  
**luagamemainui** *???* (Autoexec)  
**luagamemisc** *???* (UI, Autoexec)  
**luagamesettings** *???* (Autoexec, Gamerule)  
**luahyperspace** *"LuaHyperspace.cpp"* (Gamerule)  
**lualight** *"LuaLight.cpp"* (Gamerule, Level)  
**lualoadlevel** *"LuaLoadLevel.cpp"* (Level)  
**LuaMenuSupport** *"MenuSupport.cpp"* (Autoexec, UI, Gamerule)  
**luanis** *???* (Gamerule)  
**luanisdebug** *???*  
**luaobjectives** *"LuaObjectives.cpp"* (Gamerule)  
**luaping** *"LuaPing.cpp"* (Gamerule)  
**luaplayer** *"LuaPlayer.cpp"* (Gamerule)  
**luaplayer\_console** *???* (Autoexec)  
**luarender** *???* (Autoexec)  
**luasensor** *"LuaSensor.cpp"* (Gamerule)  
**luashadow** *"LuaShadow.cpp"* (Gamerule)  
**luashipdebug** *???*  
**luasound** *"LuaSound.cpp"* (Gamerule, Level)  
**luasubtitle** *"LuaSubtitle.cpp"* (Gamerule)  
**luateamactions** *"LuaSobGroupActions.cpp"* (Gamerule)  
**luateamquery** *"LuaSobGroupQuery.cpp"* (Gamerule)  
**luauniverse** *"LuaUniverse.cpp"* (Gamerule, Autoexec)  
**luauserinterface** *???* (Autoexec, UI, Gamerule)  
**statlogging** *???* (Autoexec, UI, Gamerule, AI)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
