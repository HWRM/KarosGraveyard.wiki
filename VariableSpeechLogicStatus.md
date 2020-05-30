Homeworld 2 : [VariableSpeechLogicStatus](VariableSpeechLogicStatus.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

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

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableSpeechLogicStatus?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableSpeechLogicStatus/history "Click to view recent edits to this page") :: [2006-04-23 23:03:06](http://wiki.hw2.info/VariableSpeechLogicStatus/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableSpeechLogicStatus/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1138 seconds
