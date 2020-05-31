**Homeworld Remastered Karos Graveyard** : [Functionsettagmethod](Functionsettagmethod)

**settagmethod(\<Tag\>, \<Event\>, \<[NewMethod](NewMethod)\>)**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1))*  

*"Sets a new tag method to the given pair (\<Tag\>, \<Event\>) and returns the old method. If \<[NewMethod](NewMethod)\> is **nil**, then **settagmethod** restores the default behavior for the given event. This function cannot be used to set a tag method for the 'gc' event. (Such tag methods can only be manipulated by C code.)"*

  
**Example**  

`  `

  
**Arguments**  

**\<Tag\>**: the tag. Note: I'm not sure what type of variable this is. -Mikail  
**\<Event\>**: the event. Note: I'm not sure what type of variable this is. -Mikail  
**\<[NewMethod](NewMethod)\>**: the new method.

  
**Related Functions**  

[Function Reference](FunctionReference)

[LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
