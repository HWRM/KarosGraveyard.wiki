**Homeworld Remastered Karos Graveyard** : [FunctionSobGroup\_SpawnNewShipInSobGroup](FunctionSobGroup_SpawnNewShipInSobGroup)

**SobGroup\_SpawnNewShipInSobGroup(\<iPlayerIndex\>, \<sShipType\>, \<sSquadronName\>, \<sSobGroupToAddToName\>, \<sVolumeName\>)**  
  
**Description**  

Creates a \<sShipType\> named \<sSquadronName\>, places it in the middle of \<sVolumeName\>, adds it to \<sSobGroupToAddToName\>, and gives it to \<iPlayerIndex\>.  
Note: any type of ship may be spawned, unlike [SobGroup\_CreateShip](FunctionSobGroup_CreateShip).

  
**Example** (from the HW Classic Mod)  

`SobGroup_SpawnNewShipInSobGroup(0, "Hgn_Intercepter", "NewCrateShip", "Player_Ships0", "CrateDetectVolume0")`

  
**Arguments**  

**\<iPlayerIndex\>**: the player who the ship will belong to.  
**\<sShipType\>**: the type of ship being spawned.  
**\<sSquadronName\>**: the name of the squadron being spawned.  
**\<sSobGroupToAddToName\>**: the name of the sobgroup the ship will be added to.  
**\<sVolumeName\>**: the name of the volume the ship will spawn into.

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

[Scope: Gametype](ScopeGameType)

[Function: SobGroup\_CreateShip](FunctionSobGroup_CreateShip)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
