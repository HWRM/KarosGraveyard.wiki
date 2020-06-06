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
GR_MULTIPLAYER GR_MULTIPLAYER  
GR_SKIRMISH GR_SKIRMISH  
GR_CAMPAIGN GR_CAMPAIGN

  
  
**luagamemainui** *???* (Autoexec)  

**Functions**  
[bindup](Functionbindup)  
[bind3](Functionbind3)  
[bind2](Functionbind2)  
[bind1](Functionbind1)  
[MainUI_UserEventData2](FunctionMainUI_UserEventData2)  
[MainUI_UserEventData](FunctionMainUI_UserEventData)  
[MainUI_UserEvent](FunctionMainUI_UserEvent)  
[MainUI_PopAllEnabledCommandStates](FunctionMainUI_PopAllEnabledCommandStates)  
[MainUI_PopEnabledCommandState](FunctionMainUI_PopEnabledCommandState)  
[MainUI_PushEnabledCommandState](FunctionMainUI_PushEnabledCommandState)  
[MainUI_DisableCommand](FunctionMainUI_DisableCommand)  
[MainUI_DisableAllCommands](FunctionMainUI_DisableAllCommands)

  
**???** *???*  

**Functions**  
[AddSubtitleEvent](FunctionAddSubtitleEvent)  
[AddSpeechEvent](FunctionAddSpeechEvent)  
[AddLocalizedText](FunctionAddLocalizedText)  
[SetSpeechFolder](FunctionSetSpeechFolder)  
**Variables**  
Actor_LocationCard  
Actor_Talorn  
Actor_AllShips3  
Actor_AllShips2  
Actor_AllShips  
Actor_Bentusi  
Actor_Chimera  
Actor_Keeper  
Actor_Makaan  
Actor_FleetCommand  
Actor_FleetIntel

  
**statlogging** *???* (Autoexec, UI, Gamerule, AI)  

**Functions**  
[Stats_ShipsCapturedInRUs](FunctionStats_ShipsCapturedInRUs)  
[Stats_ShipsLostInRUs](FunctionStats_ShipsLostInRUs)  
[Stats_ShipsCreatedInRUs](FunctionStats_ShipsCreatedInRUs)  
[Stats_SquadronsMax](FunctionStats_SquadronsMax)  
[Stats_SquadronsQueued](FunctionStats_SquadronsQueued)  
[Stats_SquadronsActive](FunctionStats_SquadronsActive)  
[Stats_ShipsCaptured](FunctionStats_ShipsCaptured)  
[Stats_ShipsFirstBuilt](FunctionStats_ShipsFirstBuilt)  
[Stats_ShipsLost](FunctionStats_ShipsLost)  
[Stats_ShipsCreated](FunctionStats_ShipsCreated)  
[Stats_SubsystemsBuiltInRUs](FunctionStats_SubsystemsBuiltInRUs)  
[Stats_HarvestersBuiltInRUs](FunctionStats_HarvestersBuiltInRUs)  
[Stats_BuildShipsBuiltInRUs](FunctionStats_BuildShipsBuiltInRUs)  
[Stats_TotalShipsBuiltInRUs](FunctionStats_TotalShipsBuiltInRUs)  
[Stats_TotalSquadLossesInRUs](FunctionStats_TotalSquadLossesInRUs)  
[Stats_TotalSquadKillsInRUs](FunctionStats_TotalSquadKillsInRUs)  
[Stats_TotalLossesInRUs](FunctionStats_TotalLossesInRUs)  
[Stats_TotalKillsInRUs](FunctionStats_TotalKillsInRUs)  
[Stats_OwnShipsCapturedInRUs](FunctionStats_OwnShipsCapturedInRUs)  
[Stats_EnemyShipsCapturedInRUs](FunctionStats_EnemyShipsCapturedInRUs)  
[Stats_SubsystemsBuilt](FunctionStats_SubsystemsBuilt)  
[Stats_HarvestersBuilt](FunctionStats_HarvestersBuilt)  
[Stats_BuildShipsBuilt](FunctionStats_BuildShipsBuilt)  
[Stats_TotalShipsBuilt](FunctionStats_TotalShipsBuilt)  
[Stats_TributeDonated](FunctionStats_TributeDonated)  
[Stats_TributeReceived](FunctionStats_TributeReceived)  
[Stats_GatheredRUSalvage](FunctionStats_GatheredRUSalvage)  
[Stats_GatheredRUNebula](FunctionStats_GatheredRUNebula)  
[Stats_GatheredRUDustCloud](FunctionStats_GatheredRUDustCloud)  
[Stats_GatheredRUAsteroid](FunctionStats_GatheredRUAsteroid)  
[Stats_GatheredRUs](FunctionStats_GatheredRUs)  
[Stats_SpentRUs](FunctionStats_SpentRUs)  
[Stats_TimeKilled](FunctionStats_TimeKilled)  
[Stats_TotalLosses](FunctionStats_TotalLosses)  
[Stats_TotalKills](FunctionStats_TotalKills)  
[Stats_OwnShipsCaptured](FunctionStats_OwnShipsCaptured)  
[Stats_EnemyShipsCaptured](FunctionStats_EnemyShipsCaptured)  
[Stats_ResearchRUValue](FunctionStats_ResearchRUValue)  
[Stats_ResearchCount](FunctionStats_ResearchCount)  
[Stats_ResearchTotal](FunctionStats_ResearchTotal)  
[Stats_DumpFramesToDisk](FunctionStats_DumpFramesToDisk)  
[Stats_PlayerAt](FunctionStats_PlayerAt)  
[Stats_PlayerCount](FunctionStats_PlayerCount)  
[Stats_TotalDuration](FunctionStats_TotalDuration)

  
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
player_total  
player_max  
player_min  
player_all  
player_ally  
player_enemy  
These look like variables.  
Player_Self  
Player_IsEnemy  
PlayersMilitary_AntiFrigate  
PlayersMilitary_AntiCorvette  
PlayersMilitary_AntiFighter  
PlayersMilitary_Threat  
PlayersMilitary_Total  
PlayersMilitary_Frigate  
PlayersMilitary_Corvette  
PlayersMilitary_Fighter  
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
LT_STRING  
LT_NUMBER  
LT_TABLE  
CPUPLAYER

  
**luacpu** *???* (Gamerule)  

**Functions**  
[CPU_RemoveResourceBlob](FunctionCPU_RemoveResourceBlob)  
[CPU_SetDefendTargetCapturePriority](FunctionCPU_SetDefendTargetCapturePriority)  
[CPU_SetDefendTargetRadius](FunctionCPU_SetDefendTargetRadius)  
[CPU_SetDefendTargetPriority](FunctionCPU_SetDefendTargetPriority)  
[CPU_SetAttackTargetPriority](FunctionCPU_SetAttackTargetPriority)  
[CPU_AddDefendSobGroup](FunctionCPU_AddDefendSobGroup)  

"could not find sobgroup (%s)"  

[CPU_RemoveDefendTarget](FunctionCPU_RemoveDefendTarget)  
[CPU_AddDefendTarget](FunctionCPU_AddDefendTarget)  
[CPU_RemoveSobGroup](FunctionCPU_RemoveSobGroup)  

"could not find sobgroup (%s)"  

[CPU_AddSobGroup](FunctionCPU_AddSobGroup)  

"could not find sobgroup (%s)"  

[CPU_DoFile](FunctionCPU_DoFile)  
[CPU_DoString](FunctionCPU_DoString)  
[CPU_EnableAll](FunctionCPU_EnableAll)  
[CPU_Enable](FunctionCPU_Enable)  
[CPU_GetVarString](FunctionCPU_GetVarString)  
[CPU_GetVar](FunctionCPU_GetVar)  
[CPU_IsDebugFlagSet](FunctionCPU_IsDebugFlagSet)  
[CPU_SetDebugFlag](FunctionCPU_SetDebugFlag)  
[CPU_GetDebugFlag](FunctionCPU_GetDebugFlag)  
[CPU_SetDebugMode](FunctionCPU_SetDebugMode)  
[CPU_SetDebugPlayer](FunctionCPU_SetDebugPlayer)  
[CPU_SetDebug](FunctionCPU_SetDebug)  
[CPU_Exist](FunctionCPU_Exist)  
**Variables**  
TT_Refinery  
TT_Builder  
TT_MotherShip

  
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
[NISHandle_Invalid](FunctionNISHandle_Invalid)

  
**luanisdebug** *???*  

**Functions**  
[NISDebug_ShowInfo](FunctionNISDebug_ShowInfo)  
[NISDebug_PauseToggle](FunctionNISDebug_PauseToggle)  
[NISDebug_CameraRelease](FunctionNISDebug_CameraRelease)  
[NISDebug_RewindLots](FunctionNISDebug_RewindLots)  
[NISDebug_Rewind](FunctionNISDebug_Rewind)  
[NISDebug_PlayRelative](FunctionNISDebug_PlayRelative)  
[NISDebug_Play](FunctionNISDebug_Play)

  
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
[UI_SubtitleWide](FunctionUI_SubtitleWide)  
[UI_SubtitleNarrow](FunctionUI_SubtitleNarrow)  
[FE_FocusOnLastEvent](FunctionFE_FocusOnLastEvent)  
[UI_StartGameWithSelectedLevel](FunctionUI_StartGameWithSelectedLevel)  
[FE_TaskbarIgnoreProfilePhase](FunctionFE_TaskbarIgnoreProfilePhase)  
[FE_GetCurrentPlayerIndex](FunctionFE_GetCurrentPlayerIndex)  
[FE_NextTutorial](FunctionFE_NextTutorial)  
[FE_Retire](FunctionFE_Retire)  
[FE_LoadGameScreen_RecordedGame](FunctionFE_LoadGameScreen_RecordedGame)  
[FE_LoadGameScreen_Campaign](FunctionFE_LoadGameScreen_Campaign)  
[FE_SaveGameScreen_Campaign](FunctionFE_SaveGameScreen_Campaign)  
[FE_LoadGameScreen](FunctionFE_LoadGameScreen)  
[FE_SaveGameScreen](FunctionFE_SaveGameScreen)  
[FE_RestartGame](FunctionFE_RestartGame)  
[FE_ExitToWindows](FunctionFE_ExitToWindows)  
[FE_ExitToMainMenu](FunctionFE_ExitToMainMenu)  
[Profile_UnlockMovies](FunctionProfile_UnlockMovies) singleplayer only  
[Profile_UnlockAll](FunctionProfile_UnlockAll) singleplayer only  
[Profile_SetMissionsComplete](FunctionProfile_SetMissionsComplete) singleplayer only  
[Profile_SetSingleMissionComplete](FunctionProfile_SetSingleMissionComplete) singleplayer only  
[FE_ExitToMainMenuYes](FunctionFE_ExitToMainMenuYes) Only in the demo.

  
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
[Pebble_Distribute](FunctionPebble_Distribute)  
[Enable_Pebble_Distribution](FunctionEnable_Pebble_Distribution)  
[Camera_PanCmd](FunctionCamera_PanCmd)  
[UI_ToggleScreenGameRubrick](FunctionUI_ToggleScreenGameRubrick)  
[LODFX_ForceFull](FunctionLODFX_ForceFull)  
[LOD_SetAllowGoblins](FunctionLOD_SetAllowGoblins)  
[LOD_SetDesiredFPS](FunctionLOD_SetDesiredFPS)  
[LOD_SetEnabled](FunctionLOD_SetEnabled)  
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
[Sound_ToggleSpeech](FunctionSound_ToggleSpeech)  
[Sound_ToggleMusic](FunctionSound_ToggleMusic)  
[Sound_Reload](FunctionSound_Reload)  
[gamemisc_dumprules](Functiongamemisc_dumprules)  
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
[Scar_ReloadFile](FunctionScar_ReloadFile)  
[Scar_Reload](FunctionScar_Reload) Scar_Reload Scar_Reload]]]]  
**Variables**  
PS_ModDown  
PS_ModUp  
PS_Right  
PS_Left  
PS_Down  
PS_Up  
TO_RallyPointsAll

  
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
[UI_AddToEventScreen](FunctionUI_AddToEventScreen)  
[UI_ClearEventScreen](FunctionUI_ClearEventScreen)  
[UI_IsNamedElementVisible](FunctionUI_IsNamedElementVisible)  
[UI_IsScreenActive](FunctionUI_IsScreenActive)  
[UI_PlaySound](FunctionUI_PlaySound)  
[UI_ScreenIsActive](FunctionUI_ScreenIsActive)  
[UI_SetElementPosition](FunctionUI_SetElementPosition)  
[UI_SetElementSize](FunctionUI_SetElementSize)  
[UI_GetScreenID](FunctionUI_GetScreenID)  
[UI_GetCurrentScreenID](FunctionUI_GetCurrentScreenID)  
[UI_SetPreviousScreen](FunctionUI_SetPreviousScreen)  
[UI_SetNextScreen](FunctionUI_SetNextScreen)  
[UI_PreviousScreen](FunctionUI_PreviousScreen)  
[UI_NextScreen](FunctionUI_NextScreen)  
[UI_DialogCancelID](FunctionUI_DialogCancelID)  
[UI_DialogAcceptID](FunctionUI_DialogAcceptID)  
[UI_DialogAccept](FunctionUI_DialogAccept)  
[UI_DialogCancel](FunctionUI_DialogCancel)  
[UI_ShowDialog](FunctionUI_ShowDialog)  
[UI_PopState](FunctionUI_PopState)  
[UI_PushState](FunctionUI_PushState)  
[UI_SetInterfaceVisible](FunctionUI_SetInterfaceVisible)  
[UI_SetInterfaceEnabled](FunctionUI_SetInterfaceEnabled)  
[UI_SetScreenVisible](FunctionUI_SetScreenVisible)  
[UI_SetScreenEnabled](FunctionUI_SetScreenEnabled)  
[UI_SetButtonPressed](FunctionUI_SetButtonPressed)  
[UI_StopFlashButton](FunctionUI_StopFlashButton)  
[UI_FlashButton](FunctionUI_FlashButton)  
[UI_ExitApp](FunctionUI_ExitApp)  
[UI_GiveFocus](FunctionUI_GiveFocus)  
[UI_SetElementVisible](FunctionUI_SetElementVisible)  
[UI_SetElementEnabled](FunctionUI_SetElementEnabled)  
[UI_ReloadCurrentScreen](FunctionUI_ReloadCurrentScreen)  
[UI_ReloadScreen](FunctionUI_ReloadScreen)  
[UI_ReloadAllScreens](FunctionUI_ReloadAllScreens)  
[UI_SetLabelTextHotkey](FunctionUI_SetLabelTextHotkey)  
[UI_SetTextLabelText](FunctionUI_SetTextLabelText)  
[UI_SetButtonTextHotkey](FunctionUI_SetButtonTextHotkey)  
[UI_ToggleScreenElement](FunctionUI_ToggleScreenElement)  
[UI_ToggleScreen](FunctionUI_ToggleScreen)  
[UI_HideScreen](FunctionUI_HideScreen)  
[UI_ShowScreen](FunctionUI_ShowScreen)

  
**??? LuaRuleSystem** *???* (Autoexec, UI, Gamerule)  

**Functions**  
[Rule_Exists](FunctionRule_Exists)  
[Rule_AddInterval](FunctionRule_AddInterval)  
[Rule_Remove](FunctionRule_Remove)  
[Rule_Add](FunctionRule_Add)

  
**??? ScarEventSystem** *???* (Gamerule)  

**Functions**  
[Event_Stop](FunctionEvent_Stop)  
[Event_IsDone](FunctionEvent_IsDone)  
[Event_Start](FunctionEvent_Start)

  
**luacamera** *"LuaCamera.cpp"* (Autoexec, Gamerule)  

**Functions**  
[Camera_AllowControl](FunctionCamera_AllowControl)  
[Camera_FocusVolumeKeepingEyePosition](FunctionCamera_FocusVolumeKeepingEyePosition)  

"could not find volume (%s)"  

[Camera_AltFocusWithVolume](FunctionCamera_AltFocusWithVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[Camera_AltFocus](FunctionCamera_AltFocus)  
[Camera_GetLastZoomAmount](FunctionCamera_GetLastZoomAmount)  
[Camera_Interpolate](FunctionCamera_Interpolate)  
[Camera_ZoomClose](FunctionCamera_ZoomClose)  
[Camera_GetDistanceToSobGroup](FunctionCamera_GetDistanceToSobGroup)  

"could not find sobgroup (%s)"  

[Camera_IsFocused](FunctionCamera_IsFocused)  
[Camera_PlayerHasFocused](FunctionCamera_PlayerHasFocused)  

"could not find sobgroup (%s)"  

[Camera_ResetFocused](FunctionCamera_ResetFocused)  
[Camera_UsePanning](FunctionCamera_UsePanning)  
[Camera_PlayerHasPanned](FunctionCamera_PlayerHasPanned)  
[Camera_ResetPanned](FunctionCamera_ResetPanned)  
[Camera_PlayerHasRotated](FunctionCamera_PlayerHasRotated)  
[Camera_ResetRotated](FunctionCamera_ResetRotated)  
[Camera_UseCameraPoint](FunctionCamera_UseCameraPoint)  

"Invalid name here"  

[Camera_SetLetterboxStateNoUI](FunctionCamera_SetLetterboxStateNoUI)  
[Camera_SetLetterboxState](FunctionCamera_SetLetterboxState)  
[Camera_FocusRestore](FunctionCamera_FocusRestore)  
[Camera_FocusSave](FunctionCamera_FocusSave)  
[Camera_FocusCancel](FunctionCamera_FocusCancel)  
[Camera_FocusVolumeWithBuffer](FunctionCamera_FocusVolumeWithBuffer)  

"Invalid distance: %.3f"  
"Invalid Time value %f:"  
"could not find volume (%s)"  

[Camera_FocusVolume](FunctionCamera_FocusVolume)  

"Obsolete use Camera_FocusVolumeWithBuffer"  

[Camera_FocusSobGroupWithBuffer](FunctionCamera_FocusSobGroupWithBuffer)  

"Invalid Distance:%.3f"  
"Invalid Time value %f:"  
"could not find sobgroup (%s)"  

[Camera_FocusSobGroup](FunctionCamera_FocusSobGroup)

  
**luauniverse** *"LuaUniverse.cpp"* (Gamerule, Autoexec)  

**Functions**  
[Universe_ClipToWorldBounds](FunctionUniverse_ClipToWorldBounds)  
[Universe_GetWorldBounds](FunctionUniverse_GetWorldBounds)  
[Volume_Delete](FunctionVolume_Delete)  
[Volume_AddCube](FunctionVolume_AddCube)  
[Volume_AddSphere](FunctionVolume_AddSphere)  
[SetStartFleetSuffix](FunctionSetStartFleetSuffix)  
[Preload_Ship](FunctionPreload_Ship)  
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
[EventPointer_Remove](FunctionEventPointer_Remove)  
[EventPointer_AddSubSystemFromSobGroup](FunctionEventPointer_AddSubSystemFromSobGroup)  

"could not find subsystem (%s) on sobgroup (%s)"  
"could not find sobgroup (%s)"  

[EventPointer_AddSobGroup](FunctionEventPointer_AddSobGroup)  

"sobgroup is empty (%s)"  
"could not find sobgroup (%s)"  

[EventPointer_AddVolume](FunctionEventPointer_AddVolume)  

"invalid radius (%d)"  
"could not find volume (%s)"  

[FOW_ForceUpdate](FunctionFOW_ForceUpdate)  
[Wait_End](FunctionWait_End)  
[Wait_Start](FunctionWait_Start)  
[BreakAlliance](FunctionBreakAlliance)  
[SetAlliance](FunctionSetAlliance)  

"Invalid player id, player0:%d, player1:%d"  

[AreAllied](FunctionAreAllied)  

"Invalid player id, player0:%d, player1:%d"  

[Universe_AllowClicks](FunctionUniverse_AllowClicks)  
[Universe_GetCurrentMoveHeight](FunctionUniverse_GetCurrentMoveHeight)  
[Universe_MoveRestrictToVolume](FunctionUniverse_MoveRestrictToVolume)  
[Universe_AllowSelect](FunctionUniverse_AllowSelect)  
[Universe_IsPiePlateActive](FunctionUniverse_IsPiePlateActive)  
[Universe_EnableCmd](FunctionUniverse_EnableCmd)  

"Cannot disable [CancelCommand](CancelCommand)"  

[Universe_Fade](FunctionUniverse_Fade)  
[Universe_FadeNebula](FunctionUniverse_FadeNebula)  

"could not find nebula (%s)"  

[Universe_AllowPlayerOrders](FunctionUniverse_AllowPlayerOrders)  
[Universe_NebulaDelete](FunctionUniverse_NebulaDelete)  
[Universe_EnableSkip](FunctionUniverse_EnableSkip)  
[Universe_SetAvoidance](FunctionUniverse_SetAvoidance)  
[Universe_SlowDown](FunctionUniverse_SlowDown)  
[Universe_Pause](FunctionUniverse_Pause)  
[Universe_PlayerCount](FunctionUniverse_PlayerCount)  
[Universe_CurrentPlayer](FunctionUniverse_CurrentPlayer)  
[Universe_GameTime](FunctionUniverse_GameTime)  
[Universe_LockXZ](FunctionUniverse_LockXZ)  

"could not find volume (%s)"  

[MUI_TempWaypointCommand](FunctionMUI_TempWaypointCommand)  
[MUI_ScuttleCommand](FunctionMUI_ScuttleCommand)  
[MUI_DeployMinesCommand](FunctionMUI_DeployMinesCommand)  
[MUI_SensorPingCommand](FunctionMUI_SensorPingCommand)  
[MUI_CaptureCommand](FunctionMUI_CaptureCommand)  
[MUI_CloakCommand](FunctionMUI_CloakCommand)  
[MUI_DefenseFieldCommand](FunctionMUI_DefenseFieldCommand)  
[MUI_MilitaryCommand](FunctionMUI_MilitaryCommand)  
[MUI_MoveAttackCommand](FunctionMUI_MoveAttackCommand)  
[MUI_DropMinesCommand](FunctionMUI_DropMinesCommand)  
[MUI_RetireCommand](FunctionMUI_RetireCommand)  
[MUI_SetRallyObject](FunctionMUI_SetRallyObject)  
[MUI_SetRallyPoint](FunctionMUI_SetRallyPoint)  
[MUI_SpecialAttackCommand](FunctionMUI_SpecialAttackCommand)  
[MUI_RepairCommand](FunctionMUI_RepairCommand)  
[MUI_HyperspaceCommand](FunctionMUI_HyperspaceCommand)  
[MUI_FocusHomeCommand](FunctionMUI_FocusHomeCommand)  
[MUI_SelectAllVisibleCommand](FunctionMUI_SelectAllVisibleCommand)  
[MUI_OrderFeedbackCommand](FunctionMUI_OrderFeedbackCommand)  
[MUI_SensorsManagerToggleCommand](FunctionMUI_SensorsManagerToggleCommand)  
[MUI_ZoomCommand](FunctionMUI_ZoomCommand)  
[MUI_FocusModifierCommand](FunctionMUI_FocusModifierCommand)  
[MUI_ControlModifierCommand](FunctionMUI_ControlModifierCommand)  
[MUI_ShiftModifierCommand](FunctionMUI_ShiftModifierCommand)  
[MUI_HarvestCommand](FunctionMUI_HarvestCommand)  
[MUI_ParadeCommand](FunctionMUI_ParadeCommand)  
[MUI_GuardCommand](FunctionMUI_GuardCommand)  
[MUI_DockCommand](FunctionMUI_DockCommand)  
[MUI_TacticalOverlayToggleCommand](FunctionMUI_TacticalOverlayToggleCommand)  
[MUI_SetSelectionCommand](FunctionMUI_SetSelectionCommand)  
[MUI_SelectGroupCommand](FunctionMUI_SelectGroupCommand)  
[MUI_CreateGroupCommand](FunctionMUI_CreateGroupCommand)  
[MUI_StopCommand](FunctionMUI_StopCommand)  
[MUI_MoveCommand](FunctionMUI_MoveCommand)  
[MUI_AttackCommand](FunctionMUI_AttackCommand)  
[MUI_PreviousFocusCommand](FunctionMUI_PreviousFocusCommand)  
[MUI_NextFocusCommand](FunctionMUI_NextFocusCommand)  
[MUI_FocusCommand](FunctionMUI_FocusCommand)  
[MUI_DeleteCommand](FunctionMUI_DeleteCommand)  
[MUI_WaypointModeCommand](FunctionMUI_WaypointModeCommand)  
[MUI_WaypointCommand](FunctionMUI_WaypointCommand)  
[MUI_CancelCommand](FunctionMUI_CancelCommand)

  
**luaplayer** *"LuaPlayer.cpp"* (Gamerule)  

**Functions**  
[Player_GetNumberOfSquadronsOfTypeAwakeOrSleeping](FunctionPlayer_GetNumberOfSquadronsOfTypeAwakeOrSleeping)  

"could not get player %d"  

[Player_AllowDockFromUIOverride](FunctionPlayer_AllowDockFromUIOverride)  

"unable to find player %d"  

[Player_GetName](FunctionPlayer_GetName)  
[Player_GetRace](FunctionPlayer_GetRace)  

"could not get player %d"  

[Player_GetRU](FunctionPlayer_GetRU)  

"could not find player (%d)"  

[Player_HasQueuedBuild](FunctionPlayer_HasQueuedBuild)  

"unable to find player %d"  
"could not identify ship (%s)"  

[Player_HasQueuedResearch](FunctionPlayer_HasQueuedResearch)  

"could not find player %d"  

[Player_GrantAllResearch](FunctionPlayer_GrantAllResearch)  

"unable to find player %d"  

[Player_InstantlyGatherAllResources](FunctionPlayer_InstantlyGatherAllResources)  

"could not get player %d"  

[Player_NumberOfAwakeShips](FunctionPlayer_NumberOfAwakeShips)  

"could not get player %d"  

[Player_InstantDockAndParade](FunctionPlayer_InstantDockAndParade)  

"could not find any ships in (%s)"  
"sob group was empty (%s)"  
"could not find sobgroup (%s)"  
"could not get player %d"  

[Player_ShareVision](FunctionPlayer_ShareVision)  

"no player with index %d"  

[Player_SetPlayerName](FunctionPlayer_SetPlayerName)  

"unable to find player %d"  

[Player_FillSobGroupInVolume](FunctionPlayer_FillSobGroupInVolume)  

"could not find volume (%s)"  
"unable to find player %d"  
"could not find sobgroup (%s)"  

[Player_SetBadgeTexture](FunctionPlayer_SetBadgeTexture)  

"unable to find player %d"  

[Player_SetTeamColours](FunctionPlayer_SetTeamColours)  

"unable to find player %d"  

[Player_FillProximitySobGroup](FunctionPlayer_FillProximitySobGroup)  

"could not find player (%d)"  
"could not find sobgroup (%s)"  

[Player_IsShipInVolume](FunctionPlayer_IsShipInVolume)  

"could not find volume (%s)"  
"could not find player (%d)"  

[Player_GetShipsByType](FunctionPlayer_GetShipsByType)  

"unable to find player %d"  

[Player_FillShipsByType](FunctionPlayer_FillShipsByType)  

"unable to find player %d"  
"could not find sobgroup (%s)"  

[Player_SetDefaultShipTactic](FunctionPlayer_SetDefaultShipTactic)  

"unable to find player %d"  

[Player_HasShipWithBuildQueue](FunctionPlayer_HasShipWithBuildQueue)  

"unable to find player %d"  

[Player_Kill](FunctionPlayer_Kill)  

"unable to find player %d"  

[Player_IsAlive](FunctionPlayer_IsAlive)  

"unable to find player %d"  

[Player_SetBounty](FunctionPlayer_SetBounty)  
[Player_SetRU](FunctionPlayer_SetRU)  

"could not find player (%d)"  

[Player_UnrestrictBuildOption](FunctionPlayer_UnrestrictBuildOption)  

"unable to unrestrict (%s)"  
"unable to find player %d"  

[Player_RestrictBuildOption](FunctionPlayer_RestrictBuildOption)  

"unable to restrict (%s)"  
"unable to find player %d"  

[Player_GrantResearchOption](FunctionPlayer_GrantResearchOption)  

"unable to grant (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

[Player_UnrestrictResearchOption](FunctionPlayer_UnrestrictResearchOption)  

"unable to unrestrict (%s)"  
"could not find research to unrestrict (%s)"  
"unable to find player %d"  

[Player_RestrictResearchOption](FunctionPlayer_RestrictResearchOption)  

"unable to restrict (%s)"  
"could not find research to restrict (%s)"  
"unable to find player %d"  

[Player_HasResearch](FunctionPlayer_HasResearch)  

"could not find player %d"  

[Player_CanResearch](FunctionPlayer_CanResearch)  

"could not find player %d"  

[Player_CancelResearch](FunctionPlayer_CancelResearch)  

"unable to cancel (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

[Player_Research](FunctionPlayer_Research)  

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
[UI_UnBindKeyEvent](FunctionUI_UnBindKeyEvent)  
[UI_BindKeyEvent](FunctionUI_BindKeyEvent)

  
**luafx** *"LuaFX.cpp"* (Gamerule)  

**Functions**  
[FX_Lights](FunctionFX_Lights)  
[FX_StopEvent](FunctionFX_StopEvent)  

"could not find sobgroup (%s)"  

[FX_StartEvent](FunctionFX_StartEvent)  

"could not find sobgroup (%s)"  

[FX_DestroyEffectOnBackground](FunctionFX_DestroyEffectOnBackground)  
[FX_StopEffectOnBackground](FunctionFX_StopEffectOnBackground)  
[FX_PlayEffectOnBackgroundVolume](FunctionFX_PlayEffectOnBackgroundVolume)  

"could not find object to spawn effect from (%s)"  

[FX_PlayEffectOnBackground](FunctionFX_PlayEffectOnBackground)  
[FX_FlushLod](FunctionFX_FlushLod)  
[FX_Flush](FunctionFX_Flush)  
[FX_StopEffect](FunctionFX_StopEffect)  
[FX_PlayEffectBetweenPoints](FunctionFX_PlayEffectBetweenPoints)  

"could not spawn effect (%s)"  
"could not find object to spawn effect to (%s)"  
"could not find object to spawn effect from (%s)"  

[FX_PlayEffect](FunctionFX_PlayEffect)  

"could not find object to spawn effect from (%s)"  
"could not spawn effect (%s)"

  
**luashadow** *"LuaShadow.cpp"* (Gamerule)  

**Functions**  
[setLevelShadowColour](FunctionsetLevelShadowColour)

  
**luasound** *"LuaSound.cpp"* (Gamerule, Level)  

**Functions**  
[Sound_SFXPlay3D](FunctionSound_SFXPlay3D)  

"could not find volume (%s)"  

[Sound_SFXPlay3DPos](FunctionSound_SFXPlay3DPos)  
[Sound_SetMuteActor](FunctionSound_SetMuteActor)  
[Sound_ExitIntelEvent](FunctionSound_ExitIntelEvent)  
[Sound_EnterIntelEvent](FunctionSound_EnterIntelEvent)  
[Sound_EnableAllSpeech](FunctionSound_EnableAllSpeech)  
[Sound_StingerPlay](FunctionSound_StingerPlay)  
[Sound_MusicPlayType](FunctionSound_MusicPlayType)  
[Sound_MusicPlay](FunctionSound_MusicPlay)  
[Sound_SpeechSubtitlePath](FunctionSound_SpeechSubtitlePath)  
[Sound_SpeechPlay](FunctionSound_SpeechPlay)  
[setDefaultMusic](FunctionsetDefaultMusic)  
[setMusicPath](FunctionsetMusicPath)  
**Variables**  
MUS_Stinger  
MUS_Battle  
MUS_Staging  
MUS_Ambient

  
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
[dr_clear](Functiondr_clear)  
[dr_setautoclear](Functiondr_setautoclear)  
[dr_text2d](Functiondr_text2d)  
[dr_setdisplay](Functiondr_setdisplay)

  
**luaATI** *"LuaATI.cpp"* (Gamerule)  

**Functions**  
[ATI_Clear](FunctionATI_Clear)  
[ATI_Display3D](FunctionATI_Display3D)  
[ATI_Display2D](FunctionATI_Display2D)  
[ATI_AddGraphic3D](FunctionATI_AddGraphic3D)  
[ATI_AddGraphic2D](FunctionATI_AddGraphic2D)  
[ATI_AddScale](FunctionATI_AddScale)  
[ATI_AddPosition](FunctionATI_AddPosition)  
[ATI_AddWString](FunctionATI_AddWString)  
[ATI_AddString](FunctionATI_AddString)  
[ATI_AddColour](FunctionATI_AddColour)  
[ATI_AddFloat](FunctionATI_AddFloat)  
[ATI_CreateParameters](FunctionATI_CreateParameters)  
[ATI_LoadTemplates](FunctionATI_LoadTemplates)

  
**luahyperspace** *"LuaHyperspace.cpp"* (Gamerule)  

**Functions**  
[Hyperspace_SetStateForVolume](FunctionHyperspace_SetStateForVolume)  

"could not find volume (%s)"  

[Hyperspace_SetStateForPlayer](FunctionHyperspace_SetStateForPlayer)

  
**luaping** *"LuaPing.cpp"* (Gamerule)  

**Functions**  
[Ping_AddDescription](FunctionPing_AddDescription)  

"invalid [PingID](PingID)"  

[Ping_LabelVisible](FunctionPing_LabelVisible)  

"invalid [PingID](PingID)"  

[Ping_Remove](FunctionPing_Remove)  

"invalid [PingID](PingID)"  

[Ping_AddSobGroup](FunctionPing_AddSobGroup)  

"could not find sobgroup (%s)"  

[Ping_AddPoint](FunctionPing_AddPoint)  

"could not find volume (%s)"

  
  
**luasensor** *"LuaSensor.cpp"* (Gamerule)  

**Functions**  
[Sensors_EnableToggle](FunctionSensors_EnableToggle)  
[Sensors_FlashWorldPlane](FunctionSensors_FlashWorldPlane)  
[Sensors_EnableCameraZoom](FunctionSensors_EnableCameraZoom)  
[Sensors_SetZoomOutDistance](FunctionSensors_SetZoomOutDistance)  
[Sensors_SetCameraMinMax](FunctionSensors_SetCameraMinMax)  
[Sensors_Switch](FunctionSensors_Switch)  
[Sensors_ManagerIsUp](FunctionSensors_ManagerIsUp)  
[Sensors_Toggle](FunctionSensors_Toggle)  

  
**luateamactions** *"LuaSobGroupActions.cpp"* (Gamerule)  

**Functions**  
[ShipHoldLaunch](FunctionShipHoldLaunch) this is not a function but a setting for the SobGroup_SetAutoLaunch function  
[ShipHoldStayDockedAlways](FunctionShipHoldStayDockedAlways) same remark  
[ShipHoldStayDockedUpToLimit](FunctionShipHoldStayDockedUpToLimit) same remark  
[SobGroup_AbilityActivate](FunctionSobGroup_AbilityActivate)  

"could not find sobgroup (%s)"  

[SobGroup_AllowPassiveActionsAlways](FunctionSobGroup_AllowPassiveActionsAlways)  

"could not find sobgroup (%s)"  

[SobGroup_Attack](FunctionSobGroup_Attack)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_AttackPlayer](FunctionSobGroup_AttackPlayer)  

"could not find player (%d)"  
"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_AttackSobGroupHardPoint](FunctionSobGroup_AttackSobGroupHardPoint)  

"could not find sobgroup (%s)"  

[SobGroup_AutoEngineGlow](FunctionSobGroup_AutoEngineGlow)  

"could not find sobgroup (%s)"  

[SobGroup_AvoidanceIgnore](FunctionSobGroup_AvoidanceIgnore)  

"could not find sobgroup (%s)"  

[SobGroup_CaptureSobGroup](FunctionSobGroup_CaptureSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_ChangePower](FunctionSobGroup_ChangePower)  

"could not find sobgroup (%s)"  

[SobGroup_Clear](FunctionSobGroup_Clear)  

"could not find sobgroup (%s)"  

[SobGroup_Create](FunctionSobGroup_Create)  
[SobGroup_CreateShip](FunctionSobGroup_CreateShip)  

"could not create a ship in sobgroup (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_CreateSubSystem](FunctionSobGroup_CreateSubSystem)  

"either Ship doesn't have slots, slots are full, or trying to build a Race Specific subsystem"  
"could not create Subsystem (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_DeployMines](FunctionSobGroup_DeployMines)  

"no mine layer squadrons in group (%s)"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_DeSelectAll](FunctionSobGroup_DeSelectAll)  
[SobGroup_Despawn](FunctionSobGroup_Despawn)  

"could not find sobgroup (%s)"  

[SobGroup_DockSobGroup](FunctionSobGroup_DockSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_DockSobGroupInstant](FunctionSobGroup_DockSobGroupInstant)  

"could not find sobgroup (%s)"  

[SobGroup_DockSobGroupInstant](FunctionSobGroup_DockSobGroupInstant)  
[SobGroup_DoDamageProximitySobGroup](FunctionSobGroup_DoDamageProximitySobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_EnterHyperSpace](FunctionSobGroup_EnterHyperSpace)  

"could not find sobgroup (%s)"  

[SobGroup_ExitHyperSpace](FunctionSobGroup_ExitHyperSpace)  

"Trying to bring squad "%s" in Sob Group "%s" out of hyperspace but it's not in hyperspace"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_ExitHyperSpaceSobGroup](FunctionSobGroup_ExitHyperSpaceSobGroup)  

"Trying to bring squad "%s" in Sob Group "%s" out of hyperspace but it's not in hyperspace"  
"could not find sobgroup (%s)"  

[SobGroup_FillBattleScar](FunctionSobGroup_FillBattleScar)  

"could not find sobgroup (%s)"  

[SobGroup_FillBattleScar_Debug](FunctionSobGroup_FillBattleScar_Debug)  
[SobGroup_FillCompare](FunctionSobGroup_FillCompare)  

"could not find sobgroup (%s)"  

[SobGroup_FillShipsByType](FunctionSobGroup_FillShipsByType)  

"could not find sobgroup (%s)"  

[SobGroup_FillSubstract](FunctionSobGroup_FillSubstract)  

"could not find sobgroup (%s)"  

[SobGroup_FillUnion](FunctionSobGroup_FillUnion)  

"could not find sobgroup (%s)"  

[SobGroup_FollowPath](FunctionSobGroup_FollowPath)  

"could not find AI path (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_ForceStayDockedIfDocking](FunctionSobGroup_ForceStayDockedIfDocking)  

"could not find sobgroup (%s)"  

[SobGroup_FormHyperSpaceGate](FunctionSobGroup_FormHyperspaceGate)  

"could not find sobgroup (%s)"  

[SobGroup_FormStrikeGroup](FunctionSobGroup_FormStrikeGroup)  

"could not find sobgroup (%s)"  

[SobGroup_GetHardPointHealth](FunctionSobGroup_GetHardPointHealth)  

"could not find sobgroup (%s)"  

[SobGroup_GuardSobGroup](FunctionSobGroup_GuardSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_InWorldBound](FunctionSobGroup_InWorldBound)  
[SobGroup_IsSelectable](FunctionSobGroup_IsSelectable)  
[SobGroup_Kamikaze](FunctionSobGroup_Kamikaze)  

"could not find sobgroup (%s)"  

[SobGroup_Launch](FunctionSobGroup_Launch)  

"could not find sobgroup (%s)"  

[SobGroup_LoadPersistantData](FunctionSobGroup_LoadPersistantData)  
[SobGroup_MakeSelectable](FunctionSobGroup_MakeSelectable)  

"could not find sobgroup (%s)"  

[SobGroup_MakeUntargeted](FunctionSobGroup_MakeUntargeted)  
[SobGroup_ManualEngineGlow](FunctionSobGroup_ManualEngineGlow)  

"could not find sobgroup (%s)"  

[SobGroup_Move](FunctionSobGroup_Move)  

"could not find sobgroup (%s)"  
"could not find object to move to (%s)"  
"bad player index %d"  

[SobGroup_MoveToSobGroup](FunctionSobGroup_MoveToSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_OwnedBy](FunctionSobGroup_OwnedBy)  

"could not find sobgroup (%s)"  

[SobGroup_ParadeSobGroup](FunctionSobGroup_ParadeSobGroup)  
[SobGroup_RemoveType](FunctionSobGroup_RemoveType)  

"could not find sobgroup (%s)"  

[SobGroup_RepairSobGroup](FunctionSobGroup_RepairSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_ResetAvoidanceIgnore](FunctionSobGroup_ResetAvoidanceIgnore)  

"could not find sobgroup (%s)"  

[SobGroup_Resource](FunctionSobGroup_Resource)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_RestrictBuildOption](FunctionSobGroup_RestrictBuildOption)  

"could not find sobgroup (%s)"  

[SobGroup_SalvageSobGroup](FunctionSobGroup_SalvageSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_SelectSobGroup](FunctionSobGroup_SelectSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_SetAsDeployed](FunctionSobGroup_SetAsDeployed)  

"could not find sobgroup (%s)"  

[SobGroup_SetAutoLaunch](FunctionSobGroup_SetAutoLaunch)  

"could not find sobgroup (%s)"  

[SobGroup_SetBuildSpeedMultiplier](FunctionSobGroup_SetBuildSpeedMultiplier)  

"could not find sobgroup (%s)"  

[SobGroup_SetCaptureAlwaysDisables](FunctionSobGroup_SetCaptureAlwaysDisables)  

"could not find sobgroup (%s)"  

[SobGroup_SetCaptureState](FunctionSobGroup_SetCaptureState)  

"could not find sobgroup (%s)"  
"bad capture state %d"  

[SobGroup_SetDisplayedRestrictedModuleSlot](FunctionSobGroup_SetDisplayedRestrictedModuleSlot)  

"could not find sobgroup (%s)"  

[SobGroup_SetFiredAtSobGroup](FunctionSobGroup_SetFiredAtSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_SetHardPointHealth](FunctionSobGroup_SetHardPointHealth)  

"new health value (%f) is wrong, should be between 0 and 1"  
"could not find sobgroup (%s)"  

[SobGroup_SetHealth](FunctionSobGroup_SetHealth)  

"could not find sobgroup (%s)"  

[SobGroup_SetInvulnerability](FunctionSobGroup_SetInvulnerability)  

"could not find sobgroup (%s)"  

[SobGroup_SetInvulnerabilityOfHardPoint](FunctionSobGroup_SetInvulnerabilityOfHardPoint)  

"could not find sobgroup (%s)"  

[SobGroup_SetMadState](FunctionSobGroup_SetMadState)  

"could not find sobgroup (%s)"  

[SobGroup_SetSwitchOwnerFlag](FunctionSobGroup_SetSwitchOwnerFlag)  

"could not find sobgroup (%s)"  

[SobGroup_SetTactics](FunctionSobGroup_SetTactics)  

"could not find sobgroup (%s)"  
"illegal tactics value (%d)"  

[SobGroup_SetTeamColours](FunctionSobGroup_SetTeamColours)  

"could not find sobgroup (%s)"  

[SobGroup_SobGroupAdd](FunctionSobGroup_SobGroupAdd)  

"could not find sobgroup (%s)"  

[SobGroup_Spawn](FunctionSobGroup_Spawn)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_SpawnNewShipInSobGroup](FunctionSobGroup_SpawnNewShipInSobGroup)  

"failed to create a squadron of (%s)"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_Stop](FunctionSobGroup_Stop)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_SwitchOwner](FunctionSobGroup_SwitchOwner)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_TakeDamage](FunctionSobGroup_TakeDamage)  
[SobGroup_UnRestrictBuildOption](FunctionSobGroup_UnRestrictBuildOption)  

"could not find sobgroup (%s)"  

[SobGroup_UseHyperspaceGate](FunctionSobGroup_UseHyperspaceGate)  

"could not find sobgroup (%s)"

  
  
**luateamquery** *"LuaSobGroupQuery.cpp"* (Gamerule)  

**Functions**  
[FOW_RevealGroup](FunctionFOW_RevealGroup)  
[SobGroup_AreAllInHyperspace](FunctionSobGroup_AreAllInHyperspace)  

"could not find sobgroup (%s)"  

[SobGroup_AreAllInRealSpace](FunctionSobGroup_AreAllInRealSpace)  

"could not find sobgroup (%s)"  

[SobGroup_AreAnyFromTheseAttackFamilies](FunctionSobGroup_AreAnyFromTheseAttackFamilies)  

"could not find sobgroup (%s)"  

[SobGroup_AreAnyOfTheseTypes](FunctionSobGroup_AreAnyOfTheseTypes)  

"could not find sobgroup (%s)"  

[SobGroup_AreAnySquadronsInsideDustCloud](FunctionSobGroup_AreAnySquadronsInsideDustCloud)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AreAnySquadronsInsideNebula](FunctionSobGroup_AreAnySquadronsInsideNebula)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AreAnySquadronsOutsideDustCloud](FunctionSobGroup_AreAnySquadronsOutsideDustCloud)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AreAnySquadronsOutsideNebula](FunctionSobGroup_AreAnySquadronsOutsideNebula)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AssignedToGroup](FunctionSobGroup_AssignedToGroup)  

"could not find sobgroup (%s)"  

[SobGroup_CanDoAbility](FunctionSobGroup_CanDoAbility)  

"could not find sobgroup (%s)"  

[SobGroup_Count](FunctionSobGroup_Count)  

"could not find sobgroup (%s)"  

[SobGroup_CountByPlayer](FunctionSobGroup_CountByPlayer)  
[SobGroup_Empty](FunctionSobGroup_Empty)  

"could not find sobgroup (%s)"  

[SobGroup_FillProximitySobGroup](FunctionSobGroup_FillProximitySobGroup)  

"could not find sobgroup (%s)"  
"bad distance value %f, should be \>= 0"  

[SobGroup_FillSobGroupInVolume](FunctionSobGroup_FillSobGroupInVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_GetActualSpeed](FunctionSobGroup_GetActualSpeed)  

"could not find sobgroup (%s)"  

[SobGroup_GetAttackers](FunctionSobGroup_GetAttackers)  

"could not find sobgroup (%s)"  
"could not find sobgroup (%s), trying to create it"  

[SobGroup_GetPosition](FunctionSobGroup_GetPosition)  
[SobGroup_GetSobGroupBeingCapturedGroup](FunctionSobGroup_GetSobGroupBeingCapturedGroup)  

"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupCapturingGroup](FunctionSobGroup_GetSobGroupCapturingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupDockedWithGroup](FunctionSobGroup_GetSobGroupDockedWithGroup)  

"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupRepairingGroup](FunctionSobGroup_GetSobGroupRepairingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupSalvagingGroup](FunctionSobGroup_GetSobGroupSalvagingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup_GetSpeed](FunctionSobGroup_GetSpeed)  

"could not find sobgroup (%s)"  

[SobGroup_GetSquadronsInsideDustCloud](FunctionSobGroup_GetSquadronsInsideDustCloud)  

"could not find sobgroup (%s)"  
"could not find [DustCloud](DustCloud) (%s)"  

[SobGroup_GetSquadronsInsideNebula](FunctionSobGroup_GetSquadronsInsideNebula)  

"could not find sobgroup (%s)"  
"could not find nebula (%s)"  

[SobGroup_GetTactics](FunctionSobGroup_GetTactics)  

"could not find sobgroup (%s)"  

[SobGroup_GroupInGroup](FunctionSobGroup_GroupInGroup)  

"could not find sobgroup (%s)"  

[SobGroup_HasFiredAtSobGroup](FunctionSobGroup_HasFiredAtSobGroup)  
[SobGroup_HasUpgrade](FunctionSobGroup_HasUpgrade)  

"could not find sobgroup (%s)"  

[SobGroup_Health](FunctionSobGroup_Health)  

"could not find sobgroup (%s)"  

[SobGroup_HealthPercentage](FunctionSobGroup_HealthPercentage)  

"could not find sobgroup (%s)"  

[SobGroup_InStrikeGroup](FunctionSobGroup_InStrikeGroup)  

"could not find sobgroup (%s)"  

[SobGroup_IsBuilding](FunctionSobGroup_IsBuilding)  

"could not find sobgroup (%s)"  

[SobGroup_IsCloaked](FunctionSobGroup_IsCloaked)  
[SobGroup_IsDocked](FunctionSobGroup_IsDocked)  

"could not find sobgroup (%s)"  

[SobGroup_IsDockedSobGroup](FunctionSobGroup_IsDockedSobGroup)  
[SobGroup_IsDoingAbility](FunctionSobGroup_IsDoingAbility)  

"could not find sobgroup (%s)"  

[SobGroup_IsGateDeployed](FunctionSobGroup_IsGateDeployed)  

"could not find sobgroup (%s)"  

[SobGroup_IsGuardingSobGroup](FunctionSobGroup_IsGuardingSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_IsInControlGroup](FunctionSobGroup_IsInControlGroup)  

"could not find sobgroup (%s)"  

[SobGroup_IsInVolume](FunctionSobGroup_IsInVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_IsShipNearPoint](FunctionSobGroup_IsShipNearPoint)  
[SobGroup_OnScreen](FunctionSobGroup_OnScreen)  

"could not find sobgroup (%s)"  

[SobGroup_PlayerIsInSensorRange](FunctionSobGroup_PlayerIsInSensorRange)  
[SobGroup_ResearchModuleExistOrSelected](FunctionSobGroup_ResearchModuleExistOrSelected)  
[SobGroup_SalvagedByPlayer](FunctionSobGroup_SalvagedByPlayer)  

"could not find sobgroup (%s)"  

[SobGroup_Selected](FunctionSobGroup_Selected)  

"could not find sobgroup (%s)"  

[SobGroup_SetMaxSpeedMultiplier](FunctionSobGroup_SetMaxSpeedMultiplier)  
[SobGroup_SetSpeed](FunctionSobGroup_SetSpeed)  

"bad speed (%f), should be \>= 0"  
"could not find sobgroup (%s)"  

[SobGroup_SubSystemSelected](FunctionSobGroup_SubSystemSelected)  

"could not find sobgroup (%s)"  

[SobGroup_Count](FunctionSobGroup_Count)  

"could not find sobgroup (%s)"

  
  
**luaobjectives** *"LuaObjectives.cpp"* (Gamerule)  

**Functions**  
[Objective_Select](FunctionObjective_Select)  
[Objective_AddDescription](FunctionObjective_AddDescription)  
[Objective_SetState](FunctionObjective_SetState)  
[Objective_GetState](FunctionObjective_GetState)  
[Objective_Add](FunctionObjective_Add)

  
  
**luasubtitle** *"LuaSubtitle.cpp"* (Gamerule)  

**Functions**  
[Subtitle_IsMessageDone](FunctionSubtitle_IsMessageDone)  
[Subtitle_Message](FunctionSubtitle_Message)  
[Subtitle_TimeCounterEnd](FunctionSubtitle_TimeCounterEnd)  
[Subtitle_TimeCounter](FunctionSubtitle_TimeCounter)  
[LocationCard_IsDone](FunctionLocationCard_IsDone)  
[Subtitle_IsDone](FunctionSubtitle_IsDone)  
[LocationCard](FunctionLocationCard)  
[Subtitle_Add](FunctionSubtitle_Add)

  
  
**luacampaign** *"LuaCampaign.cpp"* (Gamerule)  

**Functions**  
[Campaign_QuickSaveNb](FunctionCampaign_QuickSaveNb)  
[Campaign_QuickSave](FunctionCampaign_QuickSave)  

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
**luaplayer_console** *???* (Autoexec)  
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
