**Homeworld Remastered Karos Graveyard** : [FunctionLoadSharedModel](FunctionLoadSharedModel)

**LoadSharedModel(\<rNewObjectType\>, \<sObjectToShareModelWith\>)**  
  
**Description** (information adapted from "ShipTuning.xls")  

Indicates the object-model this object will reuse.  
For example, the "Hgn\_AssaultCorvetteElite" may reuse the model from the "Hgn\_AssaultCorvette". In this case, clear the blank argument in the *Model Loading* section and set the \<sObjectToShareModelWith\> argument to "Hgn\_AssaultCorvette".  
Note: only objects of the same type may share models (e.g., ships can only share models with other ships, and asteroids can only share models with other asteroids).  
Note: this doesn't seem to work with subsystems.  
Note: according to [this post](http://web.archive.org/*/forums.relicnews.com/showthread.php?p=2164843#post2164843), this function needs to appear near the end of the .ship file or else docking paths get screwed up.

  
**Example**  

`LoadSharedModel(NewShipType, "Hgn_AssaultCorvette")`

  
**Arguments**  

**\<rNewObjectType\>:** the type of object being modified (ship, resource, etc.).  
**\<sObjectToShareModelWith\>:** the name of the object to borrow the model from.

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
