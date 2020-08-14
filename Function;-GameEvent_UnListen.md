**GameEvent_UnListen(\<iEventID\>)**

#### Description
This function cancels the registration of a game event.
Note that, if you try to run this function with a game event that hasn’t been registered with any callback function, it seems that in HWRM v1.30, the game will crash, while in HWRM v2.x, it will just generates a warning in your game log.

#### Arguments
- **\<iEventID\>**: integer, the index of the game event.

#### Scope
- [GameRule](Scope;-GameRule)
  
#### Related Pages
[GameEvent Variable Reference](Variable;-GameEvent)  
[GBX Forums - Tutorial discussion GameEvent functions how to exchange information between GameRule script and CustomCode scripts](https://forums.gearboxsoftware.com/t/tutorial-discussion-gameevent-functions-how-to-exchange-information-between-game-rule-script-and-customcode-scripts/1684200)  
[Function Reference](Function-Reference)  

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  