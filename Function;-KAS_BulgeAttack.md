**KAS_BulgeAttack(\<tParameter\>, \<sName\>, \<sName\>, \<sName\>, \<iNumber\>)**

#### Description 
Finds ships in the current team that are near to the enemy and only uses those to attack.
 
#### Example
```lua
KAS_BulgeAttack(TeamName, "GrowSelection_Penetrators", "GrowSelection_VolumeShips", "GrowSelection_Attackers", 19250)
```

#### Arguments 
- **\<tParameter\>**: sets the team. 
- **\<sName\>**: the name of the ships that are attacking. 
- **\<sName\>**: the name of the ships that are being attacked. 
- **\<sName\>**: the name of the ships that split off to attack. 
- **\<iNumber\>**: sets the radius when attacks happen. 

#### Scope
- [GameType](Scope;-GameType)

#### Related Pages 
KASUtil.lua