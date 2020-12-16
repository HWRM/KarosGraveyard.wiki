**setConcurrentBuildLimit(\<rShipTable\>,\<bBuildType\>,\<iBuildMode\>)**

#### Description
- Sets number of build queues a ship can have. 

#### Example
```lua
setConcurrentBuildLimit(NewShipType,0,2); 
```

#### Arguments
- **\<rShipTable\>**: Reference to the ship; this should be `NewShipType`.  
- **\<bBuildType\>**: Ship can build multiple ships; `1` for no and `0` for yes.  
- **\<iBuildMode\>**: Number of possible concurrent build queues.

#### Scope
- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages
- [Function Reference](Function-Reference)

## Comments
- https://forums.gearboxsoftware.com/t/rm-strange-behavior-with-concurrent-build/168027

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes  