**LoadModel(\<rNewObjectType\>, \<bEnable\>)**  
  
#### Description

Tells the game to load a HOD file with the same name and in the same directory as the ship file.  
Use [LoadSharedModel](Function;-LoadSharedModel) to load a HOD file from another ship.  
According to [this post](http://web.archive.org/*/forums.relicnews.com/showthread.php?p=2164843#post2164843), this function needs to appear near the end of the .ship file or else docking paths get screwed up.

  
#### Example

`LoadModel(NewShipType, 1)`

  
#### Arguments

**\<rNewObjectType\>:** the type of object being loaded (ship, resource, etc.).  
**\<bEnable\>:** 0 = false, 1 = true.

  
#### Related Pages

[Function Reference](Function-Reference)

[Object Scope](Scope;-Object)

[LoadSharedModel](Function;-LoadSharedModel)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
