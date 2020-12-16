**LoadModel(\<rNewObjectType\>, \<bEnable\>)**  
  
#### Description
Tells the game to load a HOD file with the same name and in the same directory as the ship file.  
Use [LoadSharedModel](Function;-LoadSharedModel) to load a HOD file from another ship.  
According to the "27th Feb 07" post [here](http://web.archive.org/web/http://forums.relicnews.com/archive/index.php?t-138719.html), this function needs to appear near the end of the .ship file or else docking paths get screwed up.

#### Example
```lua
LoadModel(NewShipType, 1)
```

#### Arguments
- **\<rNewObjectType\>:** the type of object being loaded (ship, resource, etc.).  
- **\<bEnable\>:** 0 = false, 1 = true.

#### Scope
- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages
- [Function Reference](Function-Reference)
- [LoadSharedModel](Function;-LoadSharedModel)

## Comments

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes  