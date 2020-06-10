Note: I've tried my best to guess which items are varaibles, which are functions, and which libraries they belong to. Please fix any errors or update the list with new information.  
Note: three question marks ("???") mean I don't know, or am unsure about the accuracy of my guess.  
  

-----

  

##### Legend

  

**\<Namespace\>** *\<Library File\>* (\<Usage Context\>)  

#### Functions
\<Function\>  

"\<Error Message\>"  

\<Function\>  
\<Function\>  
...  
#### Variables
\<Variable\>  
\<Variable\>  
\<Variable\>  
...

  

-----

  

##### List

  
**???** *"EngineBurn.cpp"*  

#### Functions
[setEngineBurn](Function;-setEngineBurn)  

"Invalid type for first arguement"

  
  
**???** *"EngineGlow.cpp"*  

#### Functions
[setEngineGlow](Function;-setEngineGlow)  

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

#### Functions
[setEngineTrail](Function;-setEngineTrail)  

"Invalid type for second arguement - diameterFactor"  
"Invalid type for second arguement - ufactor"  
"Invalid type for second arguement - uscrollFactor"  
"Invalid type for second arguement - bulgeFrequency"  
"Invalid type for second arguement - textureName"  
"Invalid type for second arguement - lingerTime"  
"Invalid type for second arguement - index"  
"Invalid type for first arguement"

  
  
**???** *"gameSettings.cpp"*  

#### Functions
[SetGameOption](Function;-SetGameOption)  
[SetGameType](Function;-SetGameType)  
[SetPlayerReady](Function;-SetPlayerReady)  
[SetPlayerRaceID](Function;-SetPlayerRaceID)  
[SetPlayerName](Function;-SetPlayerName)  
[SetPlayerColour](Function;-SetPlayerColour)  
[SetPlayerTeam](Function;-SetPlayerTeam)  
[SetPlayerToAI](Function;-SetPlayerToAI)  
[SetPlayerToHuman](Function;-SetPlayerToHuman)  
[GetPlayerCount](Function;-GetPlayerCount)  
[GetPlayerLocalIndex](Function;-GetPlayerLocalIndex)  
[SetRecordedGame](Function;-SetRecordedGame)  
[SetCampaignLoad](Function;-SetCampaignLoad)  
[SetCampaignLevelIndex](Function;-SetCampaignLevelIndex)  
[SetCampaignLevel](Function;-SetCampaignLevel)  
[SetSkirmishLoad](Function;-SetSkirmishLoad)  
[SetSkirmishLevel](Function;-SetSkirmishLevel)  
[GetMPScenarioName](Function;-GetMPScenarioName)  
[GetMPScenarioCount](Function;-GetMPScenarioCount)

  
  
**luaappmainui** *???* (Autoexec, UI)  

Possibly the same functions as luagamemainui.

  
  
**luaappmisc** *???* (Autoexec, UI)  

#### Functions
[GetVersionInfo](Function;-GetVersionInfo)  
[movieOutputDirectory](Function;-movieOutputDirectory)  
[movieOverExpose](Function;-movieOverExpose)  
[movieFileType](Function;-movieFileType)  
[movieRecorderStop](Function;-movieRecorderStop)  
[movieRecorderStart](Function;-movieRecorderStart)

  

**luagamesettings** *???* (Autoexec, Gamerule)  

#### Functions
[EnableBuildInBadges](Function;-EnableBuildInBadges)  
[GetGameSettingAsNumber](Function;-GetGameSettingAsNumber)  
[GetGameSettingAsString](Function;-GetGameSettingAsString)  
[GetGameRubric](Function;-GetGameRubric)  
???[dumpPlayBalanceStats](Function;-dumpPlayBalanceStats)  
#### Variables
GR_MULTIPLAYER GR_MULTIPLAYER  
GR_SKIRMISH GR_SKIRMISH  
GR_CAMPAIGN GR_CAMPAIGN

  
  
**luagamemainui** *???* (Autoexec)  

#### Functions
[bindup](Function;-bindup)  
[bind3](Function;-bind3)  
[bind2](Function;-bind2)  
[bind1](Function;-bind1)  
[MainUI_UserEventData2](Function;-MainUI_UserEventData2)  
[MainUI_UserEventData](Function;-MainUI_UserEventData)  
[MainUI_UserEvent](Function;-MainUI_UserEvent)  
[MainUI_PopAllEnabledCommandStates](Function;-MainUI_PopAllEnabledCommandStates)  
[MainUI_PopEnabledCommandState](Function;-MainUI_PopEnabledCommandState)  
[MainUI_PushEnabledCommandState](Function;-MainUI_PushEnabledCommandState)  
[MainUI_DisableCommand](Function;-MainUI_DisableCommand)  
[MainUI_DisableAllCommands](Function;-MainUI_DisableAllCommands)

  
**???** *???*  

#### Functions
[AddSubtitleEvent](Function;-AddSubtitleEvent)  
[AddSpeechEvent](Function;-AddSpeechEvent)  
[AddLocalizedText](Function;-AddLocalizedText)  
[SetSpeechFolder](Function;-SetSpeechFolder)  
#### Variables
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

#### Functions
[Stats_ShipsCapturedInRUs](Function;-Stats_ShipsCapturedInRUs)  
[Stats_ShipsLostInRUs](Function;-Stats_ShipsLostInRUs)  
[Stats_ShipsCreatedInRUs](Function;-Stats_ShipsCreatedInRUs)  
[Stats_SquadronsMax](Function;-Stats_SquadronsMax)  
[Stats_SquadronsQueued](Function;-Stats_SquadronsQueued)  
[Stats_SquadronsActive](Function;-Stats_SquadronsActive)  
[Stats_ShipsCaptured](Function;-Stats_ShipsCaptured)  
[Stats_ShipsFirstBuilt](Function;-Stats_ShipsFirstBuilt)  
[Stats_ShipsLost](Function;-Stats_ShipsLost)  
[Stats_ShipsCreated](Function;-Stats_ShipsCreated)  
[Stats_SubsystemsBuiltInRUs](Function;-Stats_SubsystemsBuiltInRUs)  
[Stats_HarvestersBuiltInRUs](Function;-Stats_HarvestersBuiltInRUs)  
[Stats_BuildShipsBuiltInRUs](Function;-Stats_BuildShipsBuiltInRUs)  
[Stats_TotalShipsBuiltInRUs](Function;-Stats_TotalShipsBuiltInRUs)  
[Stats_TotalSquadLossesInRUs](Function;-Stats_TotalSquadLossesInRUs)  
[Stats_TotalSquadKillsInRUs](Function;-Stats_TotalSquadKillsInRUs)  
[Stats_TotalLossesInRUs](Function;-Stats_TotalLossesInRUs)  
[Stats_TotalKillsInRUs](Function;-Stats_TotalKillsInRUs)  
[Stats_OwnShipsCapturedInRUs](Function;-Stats_OwnShipsCapturedInRUs)  
[Stats_EnemyShipsCapturedInRUs](Function;-Stats_EnemyShipsCapturedInRUs)  
[Stats_SubsystemsBuilt](Function;-Stats_SubsystemsBuilt)  
[Stats_HarvestersBuilt](Function;-Stats_HarvestersBuilt)  
[Stats_BuildShipsBuilt](Function;-Stats_BuildShipsBuilt)  
[Stats_TotalShipsBuilt](Function;-Stats_TotalShipsBuilt)  
[Stats_TributeDonated](Function;-Stats_TributeDonated)  
[Stats_TributeReceived](Function;-Stats_TributeReceived)  
[Stats_GatheredRUSalvage](Function;-Stats_GatheredRUSalvage)  
[Stats_GatheredRUNebula](Function;-Stats_GatheredRUNebula)  
[Stats_GatheredRUDustCloud](Function;-Stats_GatheredRUDustCloud)  
[Stats_GatheredRUAsteroid](Function;-Stats_GatheredRUAsteroid)  
[Stats_GatheredRUs](Function;-Stats_GatheredRUs)  
[Stats_SpentRUs](Function;-Stats_SpentRUs)  
[Stats_TimeKilled](Function;-Stats_TimeKilled)  
[Stats_TotalLosses](Function;-Stats_TotalLosses)  
[Stats_TotalKills](Function;-Stats_TotalKills)  
[Stats_OwnShipsCaptured](Function;-Stats_OwnShipsCaptured)  
[Stats_EnemyShipsCaptured](Function;-Stats_EnemyShipsCaptured)  
[Stats_ResearchRUValue](Function;-Stats_ResearchRUValue)  
[Stats_ResearchCount](Function;-Stats_ResearchCount)  
[Stats_ResearchTotal](Function;-Stats_ResearchTotal)  
[Stats_DumpFramesToDisk](Function;-Stats_DumpFramesToDisk)  
[Stats_PlayerAt](Function;-Stats_PlayerAt)  
[Stats_PlayerCount](Function;-Stats_PlayerCount)  
[Stats_TotalDuration](Function;-Stats_TotalDuration)

  
**???** *???*  

#### Functions
[GetUnitCapMaxForFamily](Function;-GetUnitCapMaxForFamily)  
[GetUnitCapForFamily](Function;-GetUnitCapForFamily)  
[GetUnitCapFamilyId](Function;-GetUnitCapFamilyId)  
[HighestPrioritySubSystem](Function;-HighestPrioritySubSystem)  
[FindHighDemandSubSystem](Function;-FindHighDemandSubSystem)  
[SubSystemDemandAdd](Function;-SubSystemDemandAdd)  
[SubSystemDemandGet](Function;-SubSystemDemandGet)  
[SubSystemDemandSet](Function;-SubSystemDemandSet)  
[SubSystemDemandClear](Function;-SubSystemDemandClear)  
[HighestPriorityShip](Function;-HighestPriorityShip)  
[FindHighDemandShip](Function;-FindHighDemandShip)  
[ShipDemandMaxByClass](Function;-ShipDemandMaxByClass)  
[ShipDemandSetByClass](Function;-ShipDemandSetByClass)  
[ShipDemandAddByClass](Function;-ShipDemandAddByClass)  
[ShipDemandAdd](Function;-ShipDemandAdd)  
[ShipDemandGet](Function;-ShipDemandGet)  
[ShipDemandSet](Function;-ShipDemandSet)  
[ShipDemandClear](Function;-ShipDemandClear)  
[BuildSubSystemOnShip](Function;-BuildSubSystemOnShip)  
[BuildShipCanBuild](Function;-BuildShipCanBuild)  
[BuildShipHasSubSystem](Function;-BuildShipHasSubSystem)  
[BuildShipType](Function;-BuildShipType)  
[BuildShipAt](Function;-BuildShipAt)  
[BuildShipCount](Function;-BuildShipCount)  
[RetireSubSystem](Function;-RetireSubSystem)  
[CarrierProductionSubSystem](Function;-CarrierProductionSubSystem)  
[CarrierAt](Function;-CarrierAt)  
[CarrierCount](Function;-CarrierCount)  
[CancelBuild](Function;-CancelBuild)  
[CanBuildSubSystemEver](Function;-CanBuildSubSystemEver)  
[CanBuildSubSystem](Function;-CanBuildSubSystem)  
[CanBuildEver](Function;-CanBuildEver)  
[CanBuild](Function;-CanBuild)  
[BuildSubSystem](Function;-BuildSubSystem)  
[Build](Function;-Build)  
[NumShipsBuildingSubSystems](Function;-NumShipsBuildingSubSystems)  
[NumShipsBuildingShips](Function;-NumShipsBuildingShips)  
[NumShipsBuilding](Function;-NumShipsBuilding)  
[IsBuildShipAvailable](Function;-IsBuildShipAvailable)  
[RemoveStalledBuildItems](Function;-RemoveStalledBuildItems)

  
**???** *???*  

#### Functions
[UnderAttackThreat](Function;-UnderAttackThreat)  
[UnderAttackValue](Function;-UnderAttackValue)  
[UnderAttack](Function;-UnderAttack)  
[LastTimeAttack](Function;-LastTimeAttack)  
[HaveBeenAttacked](Function;-HaveBeenAttacked)  
[GetChosenEnemy](Function;-GetChosenEnemy)  
[AttackNow](Function;-AttackNow)  
#### Variables
ACAPSHIPPRODUCTION  
FRIGATEPRODUCTION  
BCIONBEAMTURRET  
HEAVYFUSIONMISSILELAUNCHERBC

  
**???** *???* (AI)  

#### Variables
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

#### Functions
[RemoveLeastNeededItem](Function;-RemoveLeastNeededItem)  
[Rand](Function;-Rand)  
[RandomRange](Function;-RandomRange)  
[gameTime](Function;-gameTime)  
[setLevelOfDifficulty](Function;-setLevelOfDifficulty)  
[getLevelOfDifficulty](Function;-getLevelOfDifficulty)  
[getRace](Function;-getRace)  
#### Variables
LT_STRING  
LT_NUMBER  
LT_TABLE  
CPUPLAYER

  
**luacpu** *???* (Gamerule)  

#### Functions
[CPU_RemoveResourceBlob](Function;-CPU_RemoveResourceBlob)  
[CPU_SetDefendTargetCapturePriority](Function;-CPU_SetDefendTargetCapturePriority)  
[CPU_SetDefendTargetRadius](Function;-CPU_SetDefendTargetRadius)  
[CPU_SetDefendTargetPriority](Function;-CPU_SetDefendTargetPriority)  
[CPU_SetAttackTargetPriority](Function;-CPU_SetAttackTargetPriority)  
[CPU_AddDefendSobGroup](Function;-CPU_AddDefendSobGroup)  

"could not find sobgroup (%s)"  

[CPU_RemoveDefendTarget](Function;-CPU_RemoveDefendTarget)  
[CPU_AddDefendTarget](Function;-CPU_AddDefendTarget)  
[CPU_RemoveSobGroup](Function;-CPU_RemoveSobGroup)  

"could not find sobgroup (%s)"  

[CPU_AddSobGroup](Function;-CPU_AddSobGroup)  

"could not find sobgroup (%s)"  

[CPU_DoFile](Function;-CPU_DoFile)  
[CPU_DoString](Function;-CPU_DoString)  
[CPU_EnableAll](Function;-CPU_EnableAll)  
[CPU_Enable](Function;-CPU_Enable)  
[CPU_GetVarString](Function;-CPU_GetVarString)  
[CPU_GetVar](Function;-CPU_GetVar)  
[CPU_IsDebugFlagSet](Function;-CPU_IsDebugFlagSet)  
[CPU_SetDebugFlag](Function;-CPU_SetDebugFlag)  
[CPU_GetDebugFlag](Function;-CPU_GetDebugFlag)  
[CPU_SetDebugMode](Function;-CPU_SetDebugMode)  
[CPU_SetDebugPlayer](Function;-CPU_SetDebugPlayer)  
[CPU_SetDebug](Function;-CPU_SetDebug)  
[CPU_Exist](Function;-CPU_Exist)  
#### Variables
TT_Refinery  
TT_Builder  
TT_MotherShip

  
**luanis** *???* (Gamerule)  

#### Functions
[NISSetSkippable](Function;-NISSetSkippable)  
[NISDisableInterface](Function;-NISDisableInterface)  
[NISGetPlayingHandle](Function;-NISGetPlayingHandle)  
[NISComplete](Function;-NISComplete)  
[NISPlayFromGroup](Function;-NISPlayFromGroup)  

"group '%s' not found. Can't play NIS '%s'"  

[NISPlay](Function;-NISPlay)  
[NISDebug](Function;-NISDebug)  
[NISLoad](Function;-NISLoad)  
[NISSeekForward](Function;-NISSeekForward)  
[NISSeek](Function;-NISSeek)  
[NISHandle_Invalid](Function;-NISHandle_Invalid)

  
**luanisdebug** *???*  

#### Functions
[NISDebug_ShowInfo](Function;-NISDebug_ShowInfo)  
[NISDebug_PauseToggle](Function;-NISDebug_PauseToggle)  
[NISDebug_CameraRelease](Function;-NISDebug_CameraRelease)  
[NISDebug_RewindLots](Function;-NISDebug_RewindLots)  
[NISDebug_Rewind](Function;-NISDebug_Rewind)  
[NISDebug_PlayRelative](Function;-NISDebug_PlayRelative)  
[NISDebug_Play](Function;-NISDebug_Play)

  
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

#### Functions
[UI_SubtitleWide](Function;-UI_SubtitleWide)  
[UI_SubtitleNarrow](Function;-UI_SubtitleNarrow)  
[FE_FocusOnLastEvent](Function;-FE_FocusOnLastEvent)  
[UI_StartGameWithSelectedLevel](Function;-UI_StartGameWithSelectedLevel)  
[FE_TaskbarIgnoreProfilePhase](Function;-FE_TaskbarIgnoreProfilePhase)  
[FE_GetCurrentPlayerIndex](Function;-FE_GetCurrentPlayerIndex)  
[FE_NextTutorial](Function;-FE_NextTutorial)  
[FE_Retire](Function;-FE_Retire)  
[FE_LoadGameScreen_RecordedGame](Function;-FE_LoadGameScreen_RecordedGame)  
[FE_LoadGameScreen_Campaign](Function;-FE_LoadGameScreen_Campaign)  
[FE_SaveGameScreen_Campaign](Function;-FE_SaveGameScreen_Campaign)  
[FE_LoadGameScreen](Function;-FE_LoadGameScreen)  
[FE_SaveGameScreen](Function;-FE_SaveGameScreen)  
[FE_RestartGame](Function;-FE_RestartGame)  
[FE_ExitToWindows](Function;-FE_ExitToWindows)  
[FE_ExitToMainMenu](Function;-FE_ExitToMainMenu)  
[Profile_UnlockMovies](Function;-Profile_UnlockMovies) singleplayer only  
[Profile_UnlockAll](Function;-Profile_UnlockAll) singleplayer only  
[Profile_SetMissionsComplete](Function;-Profile_SetMissionsComplete) singleplayer only  
[Profile_SetSingleMissionComplete](Function;-Profile_SetSingleMissionComplete) singleplayer only  
[FE_ExitToMainMenuYes](Function;-FE_ExitToMainMenuYes) Only in the demo.

  
**luagameio** *??? "MenuSupport.cpp"* (UI, Autoexec)  

#### Functions
[SaveRecordedGame](Function;-SaveRecordedGame)  
[LoadRecordedGame](Function;-LoadRecordedGame)  
[RecordGame](Function;-RecordGame)  
[LoadGame](Function;-LoadGame)  
[SaveDetGame](Function;-SaveDetGame)  
[SaveGame](Function;-SaveGame)

  
**luagamemisc** *???* (UI, Autoexec)  

#### Functions
???[All](Function;-All)  
[ClearAllControlGroups](Function;-ClearAllControlGroups)  
[ClearSelectedFromControlGroups](Function;-ClearSelectedFromControlGroups)  
[SelectNextIdleHarvester](Function;-SelectNextIdleHarvester)  
[Pebble_Distribute](Function;-Pebble_Distribute)  
[Enable_Pebble_Distribution](Function;-Enable_Pebble_Distribution)  
[Camera_PanCmd](Function;-Camera_PanCmd)  
[UI_ToggleScreenGameRubrick](Function;-UI_ToggleScreenGameRubrick)  
[LODFX_ForceFull](Function;-LODFX_ForceFull)  
[LOD_SetAllowGoblins](Function;-LOD_SetAllowGoblins)  
[LOD_SetDesiredFPS](Function;-LOD_SetDesiredFPS)  
[LOD_SetEnabled](Function;-LOD_SetEnabled)  
[RecorderFastForwardToggle](Function;-RecorderFastForwardToggle)  
[RecorderPauseUniverse](Function;-RecorderPauseUniverse)  
[RecorderSwitchPlayer](Function;-RecorderSwitchPlayer)  
[SendPauseSubSystemOrder](Function;-SendPauseSubSystemOrder)  
[SendPauseShipOrder](Function;-SendPauseShipOrder)  
[SendCancelSubSystemOrder](Function;-SendCancelSubSystemOrder)  
[SendCancelShipOrder](Function;-SendCancelShipOrder)  
[SendBuildOrder](Function;-SendBuildOrder)  
[SelectBuildFacility](Function;-SelectBuildFacility)  
[ClearTOSettings](Function;-ClearTOSettings)  
[SetTOSettings](Function;-SetTOSettings)  
[Sound_ToggleSpeech](Function;-Sound_ToggleSpeech)  
[Sound_ToggleMusic](Function;-Sound_ToggleMusic)  
[Sound_Reload](Function;-Sound_Reload)  
[gamemisc_dumprules](Function;-gamemisc_dumprules)  
[leaveStrikeGroup](Function;-leaveStrikeGroup)  
[formStrikeGroup](Function;-formStrikeGroup)  
[pause](Function;-pause)  
[sharedVision](Function;-sharedVision)  
[setAlliance](Function;-SetAlliance)  
[proposeAlliance](Function;-proposeAlliance)  
[persistentFeedback](Function;-persistentFeedback)  
[debugRegionMode](Function;-debugRegionMode)  
[statMonLog](Function;-statMonLog)  
[statMon](Function;-statMon)  
[getSyncCheckingLevel](Function;-getSyncCheckingLevel)  
[setOutOfSync](Function;-setOutOfSync)  
[setMinLOD](Function;-setMinLOD)  
[setDetailLevel](Function;-setDetailLevel)  
[setGoblinTol](Function;-setGoblinTol)  
[toggleGoblins](Function;-toggleGoblins)  
[toggleEngineBurns](Function;-toggleEngineBurns)  
[cameraCollision](Function;-cameraCollision)  
[maxActiveLights](Function;-maxActiveLights)  
[toggleNavLights](Function;-toggleNavLights)  
[goblinAlphaInterp](Function;-goblinAlphaInterp)  
[showNISDebug](Function;-showNISDebug)  
[Scar_ReloadFile](Function;-Scar_ReloadFile)  
[Scar_Reload](Function;-Scar_Reload) Scar_Reload Scar_Reload]]]]  
#### Variables
PS_ModDown  
PS_ModUp  
PS_Right  
PS_Left  
PS_Down  
PS_Up  
TO_RallyPointsAll

  
**lualoadlevel** *"LuaLoadLevel.cpp"* (Level)  

#### Functions
[addPath](Function;-addPath)  

"Incorrect type for parameter"  

[setFXWind](Function;-setFXWind)  
[setNebulaAmbient](Function;-setNebulaAmbient)  
[setDustCloudAmbient](Function;-setDustCloudAmbient)  
[addReactiveFleetResourceSlot](Function;-addReactiveFleetResourceSlot)  
[addReactiveFleetSlot](Function;-addReactiveFleetSlot)  
[addAmbientSound](Function;-addAmbientSound)  
[addCloud](Function;-addCloud)  
[addPebble](Function;-addPebble)  
[setWorldBoundsOuter](Function;-setWorldBoundsOuter)  
[setWorldBoundsInner](Function;-setWorldBoundsInner)  

"Invalid inner value, check .level file"  
"Invalid centre value, check .level file"  

[setSensorsManagerCameraDistances](Function;-setSensorsManagerCameraDistances)  
[setSensorsThreshold](Function;-setSensorsThreshold)  
[setMaxCameraDistance](Function;-setMaxCameraDistance)  
[loadBackground](Function;-loadBackground)  
[addAxisAlignBox](Function;-addAxisAlignBox)  
[addSphere](Function;-addSphere)  
[addPoint](Function;-addPoint)  
[addNebula](Function;-addNebula)  
[addDustCloud](Function;-addDustCloud)  
[addSalvage](Function;-addSalvage)  
[addCamera](Function;-addCamera)  
[addAsteroid](Function;-addAsteroid)  
[addResourcePatch](Function;-addResourcePatch)  
[addToSOBGroup](Function;-addToSOBGroup)  
[createSOBGroup](Function;-createSOBGroup)  
[addMissile](Function;-addMissile)  
[addSquadron](Function;-addSquadron)

  
**luarender** *???* (Autoexec)  

#### Functions
[ReloadBattleScarTextures](Function;-ReloadBattleScarTextures)  
[EnableATIDisplay](Function;-EnableATIDisplay)  
[PixelHeight](Function;-PixelHeight)  
[PixelWidth](Function;-PixelWidth)  
[Wireframe](Function;-Wireframe)  
[GetFOWVis](Function;-GetFOWVis)  
[FOWVis](Function;-FOWVis)  
[ShowInfo](Function;-ShowInfo)  
[ShowWeaponDebug](Function;-ShowWeaponDebug)  
[ShowResourceDebug](Function;-ShowResourceDebug)  
[ShowUnitCaps](Function;-ShowUnitCaps)  
[ShowPathTolerance](Function;-ShowPathTolerance)  
[ShowShipDebug](Function;-ShowShipDebug)  
[ShowLevelVolumes](Function;-ShowLevelVolumes)  
[ShowBattleScar](Function;-ShowBattleScar)  
[ShowBackground](Function;-ShowBackground)  
[RenderShips](Function;-RenderShips)  
[RenderEffects](Function;-RenderEffects)  
[ShowEngines](Function;-ShowEngines)  
[ShowAIPaths](Function;-ShowAIPaths)  
[setForcedLODLevel](Function;-setForcedLODLevel)  
[setForceLOD](Function;-setForceLOD)

  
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

#### Functions
[setJointVisible](Function;-setJointVisible)  
[isAnimRunning](Function;-isAnimRunning)  
[getAnimLength](Function;-getAnimLength)  
[endEffect](Function;-endEffect)  
[startEffect](Function;-startEffect)  
[trackGunJoint](Function;-trackGunJoint)  
[getLoopCount](Function;-getLoopCount)  
[setLoopCount](Function;-setLoopCount)  
[getTime](Function;-getTime)  
[setTime](Function;-setTime)  
[getPauseTime](Function;-getPauseTime)  
[setPauseTime](Function;-setPauseTime)  
[unpauseAnim](Function;-unpauseAnim)  
[pauseAnim](Function;-pauseAnim)  
[stopAnim](Function;-stopAnim)  
[startParamAnim](Function;-startParamAnim)  
[startAnim](Function;-startAnim)  
[getState](Function;-getState)  
[setState](Function;-setState)

  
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

#### Functions
[postLevelComplete](Function;-postLevelComplete)  
[loadNIS](Function;-loadNIS)  
[playNIS](Function;-playNIS)  
[playAnimaticNis](Function;-playAnimaticNis)  
[playAnimatic](Function;-playAnimatic)  
[ZoomOut](Function;-ZoomOut)  
[ZoomIn](Function;-ZoomIn)  
[FadeOut](Function;-FadeOut)  
[FadeIn](Function;-FadeIn)  
[HyperspaceOut](Function;-HyperspaceOut)  
[HyperspaceIn](Function;-HyperspaceIn)  
[NISDirect](Function;-NISDirect)  
[GetRuleFile](Function;-GetRuleFile)

  
**luauserinterface** *???* (Autoexec, UI, Gamerule)  

#### Functions
[UI_AddToEventScreen](Function;-UI_AddToEventScreen)  
[UI_ClearEventScreen](Function;-UI_ClearEventScreen)  
[UI_IsNamedElementVisible](Function;-UI_IsNamedElementVisible)  
[UI_IsScreenActive](Function;-UI_IsScreenActive)  
[UI_PlaySound](Function;-UI_PlaySound)  
[UI_ScreenIsActive](Function;-UI_ScreenIsActive)  
[UI_SetElementPosition](Function;-UI_SetElementPosition)  
[UI_SetElementSize](Function;-UI_SetElementSize)  
[UI_GetScreenID](Function;-UI_GetScreenID)  
[UI_GetCurrentScreenID](Function;-UI_GetCurrentScreenID)  
[UI_SetPreviousScreen](Function;-UI_SetPreviousScreen)  
[UI_SetNextScreen](Function;-UI_SetNextScreen)  
[UI_PreviousScreen](Function;-UI_PreviousScreen)  
[UI_NextScreen](Function;-UI_NextScreen)  
[UI_DialogCancelID](Function;-UI_DialogCancelID)  
[UI_DialogAcceptID](Function;-UI_DialogAcceptID)  
[UI_DialogAccept](Function;-UI_DialogAccept)  
[UI_DialogCancel](Function;-UI_DialogCancel)  
[UI_ShowDialog](Function;-UI_ShowDialog)  
[UI_PopState](Function;-UI_PopState)  
[UI_PushState](Function;-UI_PushState)  
[UI_SetInterfaceVisible](Function;-UI_SetInterfaceVisible)  
[UI_SetInterfaceEnabled](Function;-UI_SetInterfaceEnabled)  
[UI_SetScreenVisible](Function;-UI_SetScreenVisible)  
[UI_SetScreenEnabled](Function;-UI_SetScreenEnabled)  
[UI_SetButtonPressed](Function;-UI_SetButtonPressed)  
[UI_StopFlashButton](Function;-UI_StopFlashButton)  
[UI_FlashButton](Function;-UI_FlashButton)  
[UI_ExitApp](Function;-UI_ExitApp)  
[UI_GiveFocus](Function;-UI_GiveFocus)  
[UI_SetElementVisible](Function;-UI_SetElementVisible)  
[UI_SetElementEnabled](Function;-UI_SetElementEnabled)  
[UI_ReloadCurrentScreen](Function;-UI_ReloadCurrentScreen)  
[UI_ReloadScreen](Function;-UI_ReloadScreen)  
[UI_ReloadAllScreens](Function;-UI_ReloadAllScreens)  
[UI_SetLabelTextHotkey](Function;-UI_SetLabelTextHotkey)  
[UI_SetTextLabelText](Function;-UI_SetTextLabelText)  
[UI_SetButtonTextHotkey](Function;-UI_SetButtonTextHotkey)  
[UI_ToggleScreenElement](Function;-UI_ToggleScreenElement)  
[UI_ToggleScreen](Function;-UI_ToggleScreen)  
[UI_HideScreen](Function;-UI_HideScreen)  
[UI_ShowScreen](Function;-UI_ShowScreen)

  
**??? LuaRuleSystem** *???* (Autoexec, UI, Gamerule)  

#### Functions
[Rule_Exists](Function;-Rule_Exists)  
[Rule_AddInterval](Function;-Rule_AddInterval)  
[Rule_Remove](Function;-Rule_Remove)  
[Rule_Add](Function;-Rule_Add)

  
**??? ScarEventSystem** *???* (Gamerule)  

#### Functions
[Event_Stop](Function;-Event_Stop)  
[Event_IsDone](Function;-Event_IsDone)  
[Event_Start](Function;-Event_Start)

  
**luacamera** *"LuaCamera.cpp"* (Autoexec, Gamerule)  

#### Functions
[Camera_AllowControl](Function;-Camera_AllowControl)  
[Camera_FocusVolumeKeepingEyePosition](Function;-Camera_FocusVolumeKeepingEyePosition)  

"could not find volume (%s)"  

[Camera_AltFocusWithVolume](Function;-Camera_AltFocusWithVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[Camera_AltFocus](Function;-Camera_AltFocus)  
[Camera_GetLastZoomAmount](Function;-Camera_GetLastZoomAmount)  
[Camera_Interpolate](Function;-Camera_Interpolate)  
[Camera_ZoomClose](Function;-Camera_ZoomClose)  
[Camera_GetDistanceToSobGroup](Function;-Camera_GetDistanceToSobGroup)  

"could not find sobgroup (%s)"  

[Camera_IsFocused](Function;-Camera_IsFocused)  
[Camera_PlayerHasFocused](Function;-Camera_PlayerHasFocused)  

"could not find sobgroup (%s)"  

[Camera_ResetFocused](Function;-Camera_ResetFocused)  
[Camera_UsePanning](Function;-Camera_UsePanning)  
[Camera_PlayerHasPanned](Function;-Camera_PlayerHasPanned)  
[Camera_ResetPanned](Function;-Camera_ResetPanned)  
[Camera_PlayerHasRotated](Function;-Camera_PlayerHasRotated)  
[Camera_ResetRotated](Function;-Camera_ResetRotated)  
[Camera_UseCameraPoint](Function;-Camera_UseCameraPoint)  

"Invalid name here"  

[Camera_SetLetterboxStateNoUI](Function;-Camera_SetLetterboxStateNoUI)  
[Camera_SetLetterboxState](Function;-Camera_SetLetterboxState)  
[Camera_FocusRestore](Function;-Camera_FocusRestore)  
[Camera_FocusSave](Function;-Camera_FocusSave)  
[Camera_FocusCancel](Function;-Camera_FocusCancel)  
[Camera_FocusVolumeWithBuffer](Function;-Camera_FocusVolumeWithBuffer)  

"Invalid distance: %.3f"  
"Invalid Time value %f:"  
"could not find volume (%s)"  

[Camera_FocusVolume](Function;-Camera_FocusVolume)  

"Obsolete use Camera_FocusVolumeWithBuffer"  

[Camera_FocusSobGroupWithBuffer](Function;-Camera_FocusSobGroupWithBuffer)  

"Invalid Distance:%.3f"  
"Invalid Time value %f:"  
"could not find sobgroup (%s)"  

[Camera_FocusSobGroup](Function;-Camera_FocusSobGroup)

  
**luauniverse** *"LuaUniverse.cpp"* (Gamerule, Autoexec)  

#### Functions
[Universe_ClipToWorldBounds](Function;-Universe_ClipToWorldBounds)  
[Universe_GetWorldBounds](Function;-Universe_GetWorldBounds)  
[Volume_Delete](Function;-Volume_Delete)  
[Volume_AddCube](Function;-Volume_AddCube)  
[Volume_AddSphere](Function;-Volume_AddSphere)  
[SetStartFleetSuffix](Function;-SetStartFleetSuffix)  
[Preload_Ship](Function;-Preload_Ship)  
[GetMultiplierForExtraRU](Function;-GetMultiplierForExtraRU)  
[GetMultiplierForExtraShips](Function;-GetMultiplierForExtraShips)  
[GetActualPlayerFleetExtraRU](Function;-GetActualPlayerFleetExtraRU)  
[GetActualPlayerFleetSizeInRU](Function;-GetActualPlayerFleetSizeInRU)  
[GetReactiveFleetExtraRU](Function;-GetReactiveFleetExtraRU)  
[GetReactiveFleetSizeInRU](Function;-GetReactiveFleetSizeInRU)  
[GetSubSystemId](Function;-GetSubSystemId)  
[GetShipId](Function;-GetShipId)  
[GetResearchId](Function;-GetResearchId)  
[RandomIntMax](Function;-RandomIntMax)  
[EventPointer_Remove](Function;-EventPointer_Remove)  
[EventPointer_AddSubSystemFromSobGroup](Function;-EventPointer_AddSubSystemFromSobGroup)  

"could not find subsystem (%s) on sobgroup (%s)"  
"could not find sobgroup (%s)"  

[EventPointer_AddSobGroup](Function;-EventPointer_AddSobGroup)  

"sobgroup is empty (%s)"  
"could not find sobgroup (%s)"  

[EventPointer_AddVolume](Function;-EventPointer_AddVolume)  

"invalid radius (%d)"  
"could not find volume (%s)"  

[FOW_ForceUpdate](Function;-FOW_ForceUpdate)  
[Wait_End](Function;-Wait_End)  
[Wait_Start](Function;-Wait_Start)  
[BreakAlliance](Function;-BreakAlliance)  
[SetAlliance](Function;-SetAlliance)  

"Invalid player id, player0:%d, player1:%d"  

[AreAllied](Function;-AreAllied)  

"Invalid player id, player0:%d, player1:%d"  

[Universe_AllowClicks](Function;-Universe_AllowClicks)  
[Universe_GetCurrentMoveHeight](Function;-Universe_GetCurrentMoveHeight)  
[Universe_MoveRestrictToVolume](Function;-Universe_MoveRestrictToVolume)  
[Universe_AllowSelect](Function;-Universe_AllowSelect)  
[Universe_IsPiePlateActive](Function;-Universe_IsPiePlateActive)  
[Universe_EnableCmd](Function;-Universe_EnableCmd)  

"Cannot disable [CancelCommand](CancelCommand)"  

[Universe_Fade](Function;-Universe_Fade)  
[Universe_FadeNebula](Function;-Universe_FadeNebula)  

"could not find nebula (%s)"  

[Universe_AllowPlayerOrders](Function;-Universe_AllowPlayerOrders)  
[Universe_NebulaDelete](Function;-Universe_NebulaDelete)  
[Universe_EnableSkip](Function;-Universe_EnableSkip)  
[Universe_SetAvoidance](Function;-Universe_SetAvoidance)  
[Universe_SlowDown](Function;-Universe_SlowDown)  
[Universe_Pause](Function;-Universe_Pause)  
[Universe_PlayerCount](Function;-Universe_PlayerCount)  
[Universe_CurrentPlayer](Function;-Universe_CurrentPlayer)  
[Universe_GameTime](Function;-Universe_GameTime)  
[Universe_LockXZ](Function;-Universe_LockXZ)  

"could not find volume (%s)"  

[MUI_TempWaypointCommand](Function;-MUI_TempWaypointCommand)  
[MUI_ScuttleCommand](Function;-MUI_ScuttleCommand)  
[MUI_DeployMinesCommand](Function;-MUI_DeployMinesCommand)  
[MUI_SensorPingCommand](Function;-MUI_SensorPingCommand)  
[MUI_CaptureCommand](Function;-MUI_CaptureCommand)  
[MUI_CloakCommand](Function;-MUI_CloakCommand)  
[MUI_DefenseFieldCommand](Function;-MUI_DefenseFieldCommand)  
[MUI_MilitaryCommand](Function;-MUI_MilitaryCommand)  
[MUI_MoveAttackCommand](Function;-MUI_MoveAttackCommand)  
[MUI_DropMinesCommand](Function;-MUI_DropMinesCommand)  
[MUI_RetireCommand](Function;-MUI_RetireCommand)  
[MUI_SetRallyObject](Function;-MUI_SetRallyObject)  
[MUI_SetRallyPoint](Function;-MUI_SetRallyPoint)  
[MUI_SpecialAttackCommand](Function;-MUI_SpecialAttackCommand)  
[MUI_RepairCommand](Function;-MUI_RepairCommand)  
[MUI_HyperspaceCommand](Function;-MUI_HyperspaceCommand)  
[MUI_FocusHomeCommand](Function;-MUI_FocusHomeCommand)  
[MUI_SelectAllVisibleCommand](Function;-MUI_SelectAllVisibleCommand)  
[MUI_OrderFeedbackCommand](Function;-MUI_OrderFeedbackCommand)  
[MUI_SensorsManagerToggleCommand](Function;-MUI_SensorsManagerToggleCommand)  
[MUI_ZoomCommand](Function;-MUI_ZoomCommand)  
[MUI_FocusModifierCommand](Function;-MUI_FocusModifierCommand)  
[MUI_ControlModifierCommand](Function;-MUI_ControlModifierCommand)  
[MUI_ShiftModifierCommand](Function;-MUI_ShiftModifierCommand)  
[MUI_HarvestCommand](Function;-MUI_HarvestCommand)  
[MUI_ParadeCommand](Function;-MUI_ParadeCommand)  
[MUI_GuardCommand](Function;-MUI_GuardCommand)  
[MUI_DockCommand](Function;-MUI_DockCommand)  
[MUI_TacticalOverlayToggleCommand](Function;-MUI_TacticalOverlayToggleCommand)  
[MUI_SetSelectionCommand](Function;-MUI_SetSelectionCommand)  
[MUI_SelectGroupCommand](Function;-MUI_SelectGroupCommand)  
[MUI_CreateGroupCommand](Function;-MUI_CreateGroupCommand)  
[MUI_StopCommand](Function;-MUI_StopCommand)  
[MUI_MoveCommand](Function;-MUI_MoveCommand)  
[MUI_AttackCommand](Function;-MUI_AttackCommand)  
[MUI_PreviousFocusCommand](Function;-MUI_PreviousFocusCommand)  
[MUI_NextFocusCommand](Function;-MUI_NextFocusCommand)  
[MUI_FocusCommand](Function;-MUI_FocusCommand)  
[MUI_DeleteCommand](Function;-MUI_DeleteCommand)  
[MUI_WaypointModeCommand](Function;-MUI_WaypointModeCommand)  
[MUI_WaypointCommand](Function;-MUI_WaypointCommand)  
[MUI_CancelCommand](Function;-MUI_CancelCommand)

  
**luaplayer** *"LuaPlayer.cpp"* (Gamerule)  

#### Functions
[Player_GetNumberOfSquadronsOfTypeAwakeOrSleeping](Function;-Player_GetNumberOfSquadronsOfTypeAwakeOrSleeping)  

"could not get player %d"  

[Player_AllowDockFromUIOverride](Function;-Player_AllowDockFromUIOverride)  

"unable to find player %d"  

[Player_GetName](Function;-Player_GetName)  
[Player_GetRace](Function;-Player_GetRace)  

"could not get player %d"  

[Player_GetRU](Function;-Player_GetRU)  

"could not find player (%d)"  

[Player_HasQueuedBuild](Function;-Player_HasQueuedBuild)  

"unable to find player %d"  
"could not identify ship (%s)"  

[Player_HasQueuedResearch](Function;-Player_HasQueuedResearch)  

"could not find player %d"  

[Player_GrantAllResearch](Function;-Player_GrantAllResearch)  

"unable to find player %d"  

[Player_InstantlyGatherAllResources](Function;-Player_InstantlyGatherAllResources)  

"could not get player %d"  

[Player_NumberOfAwakeShips](Function;-Player_NumberOfAwakeShips)  

"could not get player %d"  

[Player_InstantDockAndParade](Function;-Player_InstantDockAndParade)  

"could not find any ships in (%s)"  
"sob group was empty (%s)"  
"could not find sobgroup (%s)"  
"could not get player %d"  

[Player_ShareVision](Function;-Player_ShareVision)  

"no player with index %d"  

[Player_SetPlayerName](Function;-Player_SetPlayerName)  

"unable to find player %d"  

[Player_FillSobGroupInVolume](Function;-Player_FillSobGroupInVolume)  

"could not find volume (%s)"  
"unable to find player %d"  
"could not find sobgroup (%s)"  

[Player_SetBadgeTexture](Function;-Player_SetBadgeTexture)  

"unable to find player %d"  

[Player_SetTeamColours](Function;-Player_SetTeamColours)  

"unable to find player %d"  

[Player_FillProximitySobGroup](Function;-Player_FillProximitySobGroup)  

"could not find player (%d)"  
"could not find sobgroup (%s)"  

[Player_IsShipInVolume](Function;-Player_IsShipInVolume)  

"could not find volume (%s)"  
"could not find player (%d)"  

[Player_GetShipsByType](Function;-Player_GetShipsByType)  

"unable to find player %d"  

[Player_FillShipsByType](Function;-Player_FillShipsByType)  

"unable to find player %d"  
"could not find sobgroup (%s)"  

[Player_SetDefaultShipTactic](Function;-Player_SetDefaultShipTactic)  

"unable to find player %d"  

[Player_HasShipWithBuildQueue](Function;-Player_HasShipWithBuildQueue)  

"unable to find player %d"  

[Player_Kill](Function;-Player_Kill)  

"unable to find player %d"  

[Player_IsAlive](Function;-Player_IsAlive)  

"unable to find player %d"  

[Player_SetBounty](Function;-Player_SetBounty)  
[Player_SetRU](Function;-Player_SetRU)  

"could not find player (%d)"  

[Player_UnrestrictBuildOption](Function;-Player_UnrestrictBuildOption)  

"unable to unrestrict (%s)"  
"unable to find player %d"  

[Player_RestrictBuildOption](Function;-Player_RestrictBuildOption)  

"unable to restrict (%s)"  
"unable to find player %d"  

[Player_GrantResearchOption](Function;-Player_GrantResearchOption)  

"unable to grant (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

[Player_UnrestrictResearchOption](Function;-Player_UnrestrictResearchOption)  

"unable to unrestrict (%s)"  
"could not find research to unrestrict (%s)"  
"unable to find player %d"  

[Player_RestrictResearchOption](Function;-Player_RestrictResearchOption)  

"unable to restrict (%s)"  
"could not find research to restrict (%s)"  
"unable to find player %d"  

[Player_HasResearch](Function;-Player_HasResearch)  

"could not find player %d"  

[Player_CanResearch](Function;-Player_CanResearch)  

"could not find player %d"  

[Player_CancelResearch](Function;-Player_CancelResearch)  

"unable to cancel (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

[Player_Research](Function;-Player_Research)  

"unable to start (%s)"  
"could not find research item (%s)"  
"unable to find player %d"  

#### Variables
[AggressiveTactics](AggressiveTactics)  
[PassiveTactics](PassiveTactics)  
[DefensiveTactics](DefensiveTactics)

  
**??? Scar** *"Scar.cpp"*  

#### Functions
[OnInit](Function;-OnInit)  
[OnStartOrLoad](Function;-OnStartOrLoad)  
[UI_UnBindKeyEvent](Function;-UI_UnBindKeyEvent)  
[UI_BindKeyEvent](Function;-UI_BindKeyEvent)

  
**luafx** *"LuaFX.cpp"* (Gamerule)  

#### Functions
[FX_Lights](Function;-FX_Lights)  
[FX_StopEvent](Function;-FX_StopEvent)  

"could not find sobgroup (%s)"  

[FX_StartEvent](Function;-FX_StartEvent)  

"could not find sobgroup (%s)"  

[FX_DestroyEffectOnBackground](Function;-FX_DestroyEffectOnBackground)  
[FX_StopEffectOnBackground](Function;-FX_StopEffectOnBackground)  
[FX_PlayEffectOnBackgroundVolume](Function;-FX_PlayEffectOnBackgroundVolume)  

"could not find object to spawn effect from (%s)"  

[FX_PlayEffectOnBackground](Function;-FX_PlayEffectOnBackground)  
[FX_FlushLod](Function;-FX_FlushLod)  
[FX_Flush](Function;-FX_Flush)  
[FX_StopEffect](Function;-FX_StopEffect)  
[FX_PlayEffectBetweenPoints](Function;-FX_PlayEffectBetweenPoints)  

"could not spawn effect (%s)"  
"could not find object to spawn effect to (%s)"  
"could not find object to spawn effect from (%s)"  

[FX_PlayEffect](Function;-FX_PlayEffect)  

"could not find object to spawn effect from (%s)"  
"could not spawn effect (%s)"

  
**luashadow** *"LuaShadow.cpp"* (Gamerule)  

#### Functions
[setLevelShadowColour](Function;-setLevelShadowColour)

  
**luasound** *"LuaSound.cpp"* (Gamerule, Level)  

#### Functions
[Sound_SFXPlay3D](Function;-Sound_SFXPlay3D)  

"could not find volume (%s)"  

[Sound_SFXPlay3DPos](Function;-Sound_SFXPlay3DPos)  
[Sound_SetMuteActor](Function;-Sound_SetMuteActor)  
[Sound_ExitIntelEvent](Function;-Sound_ExitIntelEvent)  
[Sound_EnterIntelEvent](Function;-Sound_EnterIntelEvent)  
[Sound_EnableAllSpeech](Function;-Sound_EnableAllSpeech)  
[Sound_StingerPlay](Function;-Sound_StingerPlay)  
[Sound_MusicPlayType](Function;-Sound_MusicPlayType)  
[Sound_MusicPlay](Function;-Sound_MusicPlay)  
[Sound_SpeechSubtitlePath](Function;-Sound_SpeechSubtitlePath)  
[Sound_SpeechPlay](Function;-Sound_SpeechPlay)  
[setDefaultMusic](Function;-setDefaultMusic)  
[setMusicPath](Function;-setMusicPath)  
#### Variables
MUS_Stinger  
MUS_Battle  
MUS_Staging  
MUS_Ambient

  
**luafog** *"LuaFog.cpp"* (Level)  

#### Functions
[fogAddInterpolator](Function;-fogAddInterpolator)  
[fogSetType](Function;-fogSetType)  
[fogSetColour](Function;-fogSetColour)  
[fogSetDensity](Function;-fogSetDensity)  
[fogSetEnd](Function;-fogSetEnd)  
[fogSetStart](Function;-fogSetStart)  
[fogSetActive](Function;-fogSetActive)

  
**lualight** *"LuaLight.cpp"* (Gamerule, Level)  

#### Functions
[setUseLighting](Function;-setUseLighting)  
[setGlareIntensity](Function;-setGlareIntensity)  
[setLightSpecular](Function;-setLightSpecular)  
[setLightColour](Function;-setLightColour)  
[createAmbientLight](Function;-createAmbientLight)  
[createDirLight](Function;-createDirLight)

  
**???** *???* (Autoexec, UI)  

#### Functions
[dr_clear](Function;-dr_clear)  
[dr_setautoclear](Function;-dr_setautoclear)  
[dr_text2d](Function;-dr_text2d)  
[dr_setdisplay](Function;-dr_setdisplay)

  
**luaATI** *"LuaATI.cpp"* (Gamerule)  

#### Functions
[ATI_Clear](Function;-ATI_Clear)  
[ATI_Display3D](Function;-ATI_Display3D)  
[ATI_Display2D](Function;-ATI_Display2D)  
[ATI_AddGraphic3D](Function;-ATI_AddGraphic3D)  
[ATI_AddGraphic2D](Function;-ATI_AddGraphic2D)  
[ATI_AddScale](Function;-ATI_AddScale)  
[ATI_AddPosition](Function;-ATI_AddPosition)  
[ATI_AddWString](Function;-ATI_AddWString)  
[ATI_AddString](Function;-ATI_AddString)  
[ATI_AddColour](Function;-ATI_AddColour)  
[ATI_AddFloat](Function;-ATI_AddFloat)  
[ATI_CreateParameters](Function;-ATI_CreateParameters)  
[ATI_LoadTemplates](Function;-ATI_LoadTemplates)

  
**luahyperspace** *"LuaHyperspace.cpp"* (Gamerule)  

#### Functions
[Hyperspace_SetStateForVolume](Function;-Hyperspace_SetStateForVolume)  

"could not find volume (%s)"  

[Hyperspace_SetStateForPlayer](Function;-Hyperspace_SetStateForPlayer)

  
**luaping** *"LuaPing.cpp"* (Gamerule)  

#### Functions
[Ping_AddDescription](Function;-Ping_AddDescription)  

"invalid [PingID](PingID)"  

[Ping_LabelVisible](Function;-Ping_LabelVisible)  

"invalid [PingID](PingID)"  

[Ping_Remove](Function;-Ping_Remove)  

"invalid [PingID](PingID)"  

[Ping_AddSobGroup](Function;-Ping_AddSobGroup)  

"could not find sobgroup (%s)"  

[Ping_AddPoint](Function;-Ping_AddPoint)  

"could not find volume (%s)"

  
  
**luasensor** *"LuaSensor.cpp"* (Gamerule)  

#### Functions
[Sensors_EnableToggle](Function;-Sensors_EnableToggle)  
[Sensors_FlashWorldPlane](Function;-Sensors_FlashWorldPlane)  
[Sensors_EnableCameraZoom](Function;-Sensors_EnableCameraZoom)  
[Sensors_SetZoomOutDistance](Function;-Sensors_SetZoomOutDistance)  
[Sensors_SetCameraMinMax](Function;-Sensors_SetCameraMinMax)  
[Sensors_Switch](Function;-Sensors_Switch)  
[Sensors_ManagerIsUp](Function;-Sensors_ManagerIsUp)  
[Sensors_Toggle](Function;-Sensors_Toggle)  

  
**luateamactions** *"LuaSobGroupActions.cpp"* (Gamerule)  

#### Functions
[ShipHoldLaunch](Function;-ShipHoldLaunch) this is not a function but a setting for the SobGroup_SetAutoLaunch function  
[ShipHoldStayDockedAlways](Function;-ShipHoldStayDockedAlways) same remark  
[ShipHoldStayDockedUpToLimit](Function;-ShipHoldStayDockedUpToLimit) same remark  
[SobGroup_AbilityActivate](Function;-SobGroup_AbilityActivate)  

"could not find sobgroup (%s)"  

[SobGroup_AllowPassiveActionsAlways](Function;-SobGroup_AllowPassiveActionsAlways)  

"could not find sobgroup (%s)"  

[SobGroup_Attack](Function;-SobGroup_Attack)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_AttackPlayer](Function;-SobGroup_AttackPlayer)  

"could not find player (%d)"  
"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_AttackSobGroupHardPoint](Function;-SobGroup_AttackSobGroupHardPoint)  

"could not find sobgroup (%s)"  

[SobGroup_AutoEngineGlow](Function;-SobGroup_AutoEngineGlow)  

"could not find sobgroup (%s)"  

[SobGroup_AvoidanceIgnore](Function;-SobGroup_AvoidanceIgnore)  

"could not find sobgroup (%s)"  

[SobGroup_CaptureSobGroup](Function;-SobGroup_CaptureSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_ChangePower](Function;-SobGroup_ChangePower)  

"could not find sobgroup (%s)"  

[SobGroup_Clear](Function;-SobGroup_Clear)  

"could not find sobgroup (%s)"  

[SobGroup_Create](Function;-SobGroup_Create)  
[SobGroup_CreateShip](Function;-SobGroup_CreateShip)  

"could not create a ship in sobgroup (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_CreateSubSystem](Function;-SobGroup_CreateSubSystem)  

"either Ship doesn't have slots, slots are full, or trying to build a Race Specific subsystem"  
"could not create Subsystem (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_DeployMines](Function;-SobGroup_DeployMines)  

"no mine layer squadrons in group (%s)"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_DeSelectAll](Function;-SobGroup_DeSelectAll)  
[SobGroup_Despawn](Function;-SobGroup_Despawn)  

"could not find sobgroup (%s)"  

[SobGroup_DockSobGroup](Function;-SobGroup_DockSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_DockSobGroupInstant](Function;-SobGroup_DockSobGroupInstant)  

"could not find sobgroup (%s)"  

[SobGroup_DockSobGroupInstant](Function;-SobGroup_DockSobGroupInstant)  
[SobGroup_DoDamageProximitySobGroup](Function;-SobGroup_DoDamageProximitySobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_EnterHyperSpace](Function;-SobGroup_EnterHyperSpace)  

"could not find sobgroup (%s)"  

[SobGroup_ExitHyperSpace](Function;-SobGroup_ExitHyperSpace)  

"Trying to bring squad "%s" in Sob Group "%s" out of hyperspace but it's not in hyperspace"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_ExitHyperSpaceSobGroup](Function;-SobGroup_ExitHyperSpaceSobGroup)  

"Trying to bring squad "%s" in Sob Group "%s" out of hyperspace but it's not in hyperspace"  
"could not find sobgroup (%s)"  

[SobGroup_FillBattleScar](Function;-SobGroup_FillBattleScar)  

"could not find sobgroup (%s)"  

[SobGroup_FillBattleScar_Debug](Function;-SobGroup_FillBattleScar_Debug)  
[SobGroup_FillCompare](Function;-SobGroup_FillCompare)  

"could not find sobgroup (%s)"  

[SobGroup_FillShipsByType](Function;-SobGroup_FillShipsByType)  

"could not find sobgroup (%s)"  

[SobGroup_FillSubstract](Function;-SobGroup_FillSubstract)  

"could not find sobgroup (%s)"  

[SobGroup_FillUnion](Function;-SobGroup_FillUnion)  

"could not find sobgroup (%s)"  

[SobGroup_FollowPath](Function;-SobGroup_FollowPath)  

"could not find AI path (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_ForceStayDockedIfDocking](Function;-SobGroup_ForceStayDockedIfDocking)  

"could not find sobgroup (%s)"  

[SobGroup_FormHyperSpaceGate](Function;-SobGroup_FormHyperspaceGate)  

"could not find sobgroup (%s)"  

[SobGroup_FormStrikeGroup](Function;-SobGroup_FormStrikeGroup)  

"could not find sobgroup (%s)"  

[SobGroup_GetHardPointHealth](Function;-SobGroup_GetHardPointHealth)  

"could not find sobgroup (%s)"  

[SobGroup_GuardSobGroup](Function;-SobGroup_GuardSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_InWorldBound](Function;-SobGroup_InWorldBound)  
[SobGroup_IsSelectable](Function;-SobGroup_IsSelectable)  
[SobGroup_Kamikaze](Function;-SobGroup_Kamikaze)  

"could not find sobgroup (%s)"  

[SobGroup_Launch](Function;-SobGroup_Launch)  

"could not find sobgroup (%s)"  

[SobGroup_LoadPersistantData](Function;-SobGroup_LoadPersistantData)  
[SobGroup_MakeSelectable](Function;-SobGroup_MakeSelectable)  

"could not find sobgroup (%s)"  

[SobGroup_MakeUntargeted](Function;-SobGroup_MakeUntargeted)  
[SobGroup_ManualEngineGlow](Function;-SobGroup_ManualEngineGlow)  

"could not find sobgroup (%s)"  

[SobGroup_Move](Function;-SobGroup_Move)  

"could not find sobgroup (%s)"  
"could not find object to move to (%s)"  
"bad player index %d"  

[SobGroup_MoveToSobGroup](Function;-SobGroup_MoveToSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_OwnedBy](Function;-SobGroup_OwnedBy)  

"could not find sobgroup (%s)"  

[SobGroup_ParadeSobGroup](Function;-SobGroup_ParadeSobGroup)  
[SobGroup_RemoveType](Function;-SobGroup_RemoveType)  

"could not find sobgroup (%s)"  

[SobGroup_RepairSobGroup](Function;-SobGroup_RepairSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_ResetAvoidanceIgnore](Function;-SobGroup_ResetAvoidanceIgnore)  

"could not find sobgroup (%s)"  

[SobGroup_Resource](Function;-SobGroup_Resource)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_RestrictBuildOption](Function;-SobGroup_RestrictBuildOption)  

"could not find sobgroup (%s)"  

[SobGroup_SalvageSobGroup](Function;-SobGroup_SalvageSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_SelectSobGroup](Function;-SobGroup_SelectSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_SetAsDeployed](Function;-SobGroup_SetAsDeployed)  

"could not find sobgroup (%s)"  

[SobGroup_SetAutoLaunch](Function;-SobGroup_SetAutoLaunch)  

"could not find sobgroup (%s)"  

[SobGroup_SetBuildSpeedMultiplier](Function;-SobGroup_SetBuildSpeedMultiplier)  

"could not find sobgroup (%s)"  

[SobGroup_SetCaptureAlwaysDisables](Function;-SobGroup_SetCaptureAlwaysDisables)  

"could not find sobgroup (%s)"  

[SobGroup_SetCaptureState](Function;-SobGroup_SetCaptureState)  

"could not find sobgroup (%s)"  
"bad capture state %d"  

[SobGroup_SetDisplayedRestrictedModuleSlot](Function;-SobGroup_SetDisplayedRestrictedModuleSlot)  

"could not find sobgroup (%s)"  

[SobGroup_SetFiredAtSobGroup](Function;-SobGroup_SetFiredAtSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_SetHardPointHealth](Function;-SobGroup_SetHardPointHealth)  

"new health value (%f) is wrong, should be between 0 and 1"  
"could not find sobgroup (%s)"  

[SobGroup_SetHealth](Function;-SobGroup_SetHealth)  

"could not find sobgroup (%s)"  

[SobGroup_SetInvulnerability](Function;-SobGroup_SetInvulnerability)  

"could not find sobgroup (%s)"  

[SobGroup_SetInvulnerabilityOfHardPoint](Function;-SobGroup_SetInvulnerabilityOfHardPoint)  

"could not find sobgroup (%s)"  

[SobGroup_SetMadState](Function;-SobGroup_SetMadState)  

"could not find sobgroup (%s)"  

[SobGroup_SetSwitchOwnerFlag](Function;-SobGroup_SetSwitchOwnerFlag)  

"could not find sobgroup (%s)"  

[SobGroup_SetTactics](Function;-SobGroup_SetTactics)  

"could not find sobgroup (%s)"  
"illegal tactics value (%d)"  

[SobGroup_SetTeamColours](Function;-SobGroup_SetTeamColours)  

"could not find sobgroup (%s)"  

[SobGroup_SobGroupAdd](Function;-SobGroup_SobGroupAdd)  

"could not find sobgroup (%s)"  

[SobGroup_Spawn](Function;-SobGroup_Spawn)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_SpawnNewShipInSobGroup](Function;-SobGroup_SpawnNewShipInSobGroup)  

"failed to create a squadron of (%s)"  
"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_Stop](Function;-SobGroup_Stop)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_SwitchOwner](Function;-SobGroup_SwitchOwner)  

"could not find sobgroup (%s)"  
"bad player index %d"  

[SobGroup_TakeDamage](Function;-SobGroup_TakeDamage)  
[SobGroup_UnRestrictBuildOption](Function;-SobGroup_UnRestrictBuildOption)  

"could not find sobgroup (%s)"  

[SobGroup_UseHyperspaceGate](Function;-SobGroup_UseHyperspaceGate)  

"could not find sobgroup (%s)"

  
  
**luateamquery** *"LuaSobGroupQuery.cpp"* (Gamerule)  

#### Functions
[FOW_RevealGroup](Function;-FOW_RevealGroup)  
[SobGroup_AreAllInHyperspace](Function;-SobGroup_AreAllInHyperspace)  

"could not find sobgroup (%s)"  

[SobGroup_AreAllInRealSpace](Function;-SobGroup_AreAllInRealSpace)  

"could not find sobgroup (%s)"  

[SobGroup_AreAnyFromTheseAttackFamilies](Function;-SobGroup_AreAnyFromTheseAttackFamilies)  

"could not find sobgroup (%s)"  

[SobGroup_AreAnyOfTheseTypes](Function;-SobGroup_AreAnyOfTheseTypes)  

"could not find sobgroup (%s)"  

[SobGroup_AreAnySquadronsInsideDustCloud](Function;-SobGroup_AreAnySquadronsInsideDustCloud)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AreAnySquadronsInsideNebula](Function;-SobGroup_AreAnySquadronsInsideNebula)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AreAnySquadronsOutsideDustCloud](Function;-SobGroup_AreAnySquadronsOutsideDustCloud)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AreAnySquadronsOutsideNebula](Function;-SobGroup_AreAnySquadronsOutsideNebula)  

"could not find sobgroup (%s)"  
...another argument???  

[SobGroup_AssignedToGroup](Function;-SobGroup_AssignedToGroup)  

"could not find sobgroup (%s)"  

[SobGroup_CanDoAbility](Function;-SobGroup_CanDoAbility)  

"could not find sobgroup (%s)"  

[SobGroup_Count](Function;-SobGroup_Count)  

"could not find sobgroup (%s)"  

[SobGroup_CountByPlayer](Function;-SobGroup_CountByPlayer)  
[SobGroup_Empty](Function;-SobGroup_Empty)  

"could not find sobgroup (%s)"  

[SobGroup_FillProximitySobGroup](Function;-SobGroup_FillProximitySobGroup)  

"could not find sobgroup (%s)"  
"bad distance value %f, should be \>= 0"  

[SobGroup_FillSobGroupInVolume](Function;-SobGroup_FillSobGroupInVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_GetActualSpeed](Function;-SobGroup_GetActualSpeed)  

"could not find sobgroup (%s)"  

[SobGroup_GetAttackers](Function;-SobGroup_GetAttackers)  

"could not find sobgroup (%s)"  
"could not find sobgroup (%s), trying to create it"  

[SobGroup_GetPosition](Function;-SobGroup_GetPosition)  
[SobGroup_GetSobGroupBeingCapturedGroup](Function;-SobGroup_GetSobGroupBeingCapturedGroup)  

"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupCapturingGroup](Function;-SobGroup_GetSobGroupCapturingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupDockedWithGroup](Function;-SobGroup_GetSobGroupDockedWithGroup)  

"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupRepairingGroup](Function;-SobGroup_GetSobGroupRepairingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup_GetSobGroupSalvagingGroup](Function;-SobGroup_GetSobGroupSalvagingGroup)  

"could not find sobgroup (%s), trying to create it"  
"could not find sobgroup (%s)"  

[SobGroup_GetSpeed](Function;-SobGroup_GetSpeed)  

"could not find sobgroup (%s)"  

[SobGroup_GetSquadronsInsideDustCloud](Function;-SobGroup_GetSquadronsInsideDustCloud)  

"could not find sobgroup (%s)"  
"could not find [DustCloud](DustCloud) (%s)"  

[SobGroup_GetSquadronsInsideNebula](Function;-SobGroup_GetSquadronsInsideNebula)  

"could not find sobgroup (%s)"  
"could not find nebula (%s)"  

[SobGroup_GetTactics](Function;-SobGroup_GetTactics)  

"could not find sobgroup (%s)"  

[SobGroup_GroupInGroup](Function;-SobGroup_GroupInGroup)  

"could not find sobgroup (%s)"  

[SobGroup_HasFiredAtSobGroup](Function;-SobGroup_HasFiredAtSobGroup)  
[SobGroup_HasUpgrade](Function;-SobGroup_HasUpgrade)  

"could not find sobgroup (%s)"  

[SobGroup_Health](Function;-SobGroup_Health)  

"could not find sobgroup (%s)"  

[SobGroup_HealthPercentage](Function;-SobGroup_HealthPercentage)  

"could not find sobgroup (%s)"  

[SobGroup_InStrikeGroup](Function;-SobGroup_InStrikeGroup)  

"could not find sobgroup (%s)"  

[SobGroup_IsBuilding](Function;-SobGroup_IsBuilding)  

"could not find sobgroup (%s)"  

[SobGroup_IsCloaked](Function;-SobGroup_IsCloaked)  
[SobGroup_IsDocked](Function;-SobGroup_IsDocked)  

"could not find sobgroup (%s)"  

[SobGroup_IsDockedSobGroup](Function;-SobGroup_IsDockedSobGroup)  
[SobGroup_IsDoingAbility](Function;-SobGroup_IsDoingAbility)  

"could not find sobgroup (%s)"  

[SobGroup_IsGateDeployed](Function;-SobGroup_IsGateDeployed)  

"could not find sobgroup (%s)"  

[SobGroup_IsGuardingSobGroup](Function;-SobGroup_IsGuardingSobGroup)  

"could not find sobgroup (%s)"  

[SobGroup_IsInControlGroup](Function;-SobGroup_IsInControlGroup)  

"could not find sobgroup (%s)"  

[SobGroup_IsInVolume](Function;-SobGroup_IsInVolume)  

"could not find volume (%s)"  
"could not find sobgroup (%s)"  

[SobGroup_IsShipNearPoint](Function;-SobGroup_IsShipNearPoint)  
[SobGroup_OnScreen](Function;-SobGroup_OnScreen)  

"could not find sobgroup (%s)"  

[SobGroup_PlayerIsInSensorRange](Function;-SobGroup_PlayerIsInSensorRange)  
[SobGroup_ResearchModuleExistOrSelected](Function;-SobGroup_ResearchModuleExistOrSelected)  
[SobGroup_SalvagedByPlayer](Function;-SobGroup_SalvagedByPlayer)  

"could not find sobgroup (%s)"  

[SobGroup_Selected](Function;-SobGroup_Selected)  

"could not find sobgroup (%s)"  

[SobGroup_SetMaxSpeedMultiplier](Function;-SobGroup_SetMaxSpeedMultiplier)  
[SobGroup_SetSpeed](Function;-SobGroup_SetSpeed)  

"bad speed (%f), should be \>= 0"  
"could not find sobgroup (%s)"  

[SobGroup_SubSystemSelected](Function;-SobGroup_SubSystemSelected)  

"could not find sobgroup (%s)"  

[SobGroup_Count](Function;-SobGroup_Count)  

"could not find sobgroup (%s)"

  
  
**luaobjectives** *"LuaObjectives.cpp"* (Gamerule)  

#### Functions
[Objective_Select](Function;-Objective_Select)  
[Objective_AddDescription](Function;-Objective_AddDescription)  
[Objective_SetState](Function;-Objective_SetState)  
[Objective_GetState](Function;-Objective_GetState)  
[Objective_Add](Function;-Objective_Add)

  
  
**luasubtitle** *"LuaSubtitle.cpp"* (Gamerule)  

#### Functions
[Subtitle_IsMessageDone](Function;-Subtitle_IsMessageDone)  
[Subtitle_Message](Function;-Subtitle_Message)  
[Subtitle_TimeCounterEnd](Function;-Subtitle_TimeCounterEnd)  
[Subtitle_TimeCounter](Function;-Subtitle_TimeCounter)  
[LocationCard_IsDone](Function;-LocationCard_IsDone)  
[Subtitle_IsDone](Function;-Subtitle_IsDone)  
[LocationCard](Function;-LocationCard)  
[Subtitle_Add](Function;-Subtitle_Add)

  
  
**luacampaign** *"LuaCampaign.cpp"* (Gamerule)  

#### Functions
[Campaign_QuickSaveNb](Function;-Campaign_QuickSaveNb)  
[Campaign_QuickSave](Function;-Campaign_QuickSave)  

"Invalid Description"  

[setGameOver](Function;-setGameOver)  
[setMissionComplete](Function;-setMissionComplete)

  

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

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
