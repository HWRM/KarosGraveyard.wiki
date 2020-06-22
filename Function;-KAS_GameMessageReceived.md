**KAS_GameMessageReceived(\<sList\>)**

#### Description 
Returns true if any of the listed messages have been received. Resets the message queue every time it is queried, even if no match is made.

#### Example
```lua
KAS_GameMessageReceived({"Game_TaskbarOff", "Start_BuildManager", "Start_ResearchManager", "Start_LaunchManager", "KB_Sensors", "TB_SensorsManager", "SP_EscMenu"})
```
#### Arguments 
- **\<sName\>**: the list of names the messages are called.

#### Scope
- [GameType](Scope;-GameType)

#### Related Pages
KASUtil.lua