**Homeworld Remastered Karos Graveyard** : [VariableSpeechLogicStatus](VariableSpeechLogicStatus)

Found in "data\\soundscripts\\speechlogic\\status.html".  
  

-----

  
CD\_MissileIncoming = 1  
CD\_DefenseFieldFound = 2  
CD\_CapturedAtUnitCap = 3  
CD\_CaptureHalfway = 4  
CD\_CaptureStarted = 5  
CD\_ShipArrived = 8  
CD\_ShipSpotted = 9  
CD\_ShipEmergingFromHyperpace = 10  
CD\_EnemyCaptureStarted = 11  
CD\_EnteredInhibitorVolume = 14  
AggressiveTactics = 0  
DefensiveTactics = 1  
PassiveTactics = 2  
StartingRepairs = 0  
WorkingOnRepairs = 1  
FinishedRepairs = 2  
CLOUD\_OrderedToEnterNebula = 0  
CLOUD\_EnteringNebula = 1  
CLOUD\_EnteringDustcloud = 2  
CLOUD\_LostEnemy = 3  
CLOUD\_TakingDamage = 4  
CLOUD\_LostEnemyNebula = 5  
UnderAttack = 1  
Damaged = 2  
Destroyed = 3  
Repaired = 4  
  
g\_default\_frequency float  
g\_low\_frequency float  
Frequency\_Command float  
Frequency\_Status float  
Frequency\_Chatter float  
FC\_OVERRIDE\_DISTSQR float  
MAX\_CAMERA float  
TOOLOW float  
RAND\_SWITCH unknown number  
varyEngineSpeech boolian  
  
attackMap table  

\<SquadronName\> table  

\[1\] string beginning with "STATUS\_"  
\[2\] integer variable defined in "data\\soundscripts\\chatter.lua"  
\[3\] integer variable defined in "data\\soundscripts\\chatter.lua"

  
attackMapFC table  

\<SquadronName\> string beginning with "STATUS\_"

  
attackMapMak table  

\<SquadronName\> string beginning with "STATUS\_"

  
ssMap table  

\<SquadronName\> table Note: these squadrons all seem to be build-capable.  

\<UpgradeID\> table  

\[1\] string: "STATUS\_\_UnderAttack\_1"  
\[2\] string: "STATUS\_\_Damaged\_1"  
\[3\] string: "STATUS\_\_Destroyed\_1"

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
