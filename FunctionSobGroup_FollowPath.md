**Homeworld Remastered Karos Graveyard** : [FunctionSobGroup\_FollowPath](FunctionSobGroup_FollowPath)

**SobGroup\_FollowPath(\<sSobGroupName\>, \<sPathName\>, \<bForward\>, \<bLoop\>, \<bAttackMove\>)**  
  
**Description**  

Makes all squadrons in \<sSobGroupName\> follow \<sPathName\>.  
Each squadron will try and find the closest waypoint that lies along the path.

  
**Example**  

`SobGroup_FollowPath("Vgr_Carrier_Patrolling", "path_CarrierPatrol", 1, 1, 0)`

  
**Arguments**  

**\<sPathName\>**: created using [addPath](FunctionaddPath).  
**\<bForward\>**: the direction in which each squadron will follow the path. 1 = forward, 0 = reverse.  
**\<bLoop\>**: if 1, then the squadrons will loop back to the start point once they finish following the path. If 0, they will return to their original position.  
**\<bAttackMove\>**: if 1, then the squadrons will break off in order to attack anything that they encounter (as if they were on aggressive tactics).

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
