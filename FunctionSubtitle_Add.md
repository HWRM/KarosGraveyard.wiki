**Homeworld Remastered Karos Graveyard** : [FunctionSubtitle\_Add](FunctionSubtitle_Add)

**Subtitle\_Add(\<iActor\>, \<sText\>, \<fTime\>)**  
  
**Description**  

Displays at the left top of the screen an actor's image along with the specified text or pre-defined string. See [HW2\_SubTitleEvent](FunctionHW2_SubTitleEvent) for an equivalent function to be called from within an event table.

  
**Example**  

`Subtitle_Add(Actor_FleetIntel, "This is Fleet Intel", 5)`  
`Subtitle_Add(Actor_FleetIntel, "$4520", 5)`

  
**Arguments**  

**\<iActor\>:** the index number of the actor; it corresponds to iThemeNumber in [addTheme](FunctionaddTheme).  
Note: you can use the following variables in place of the actor's index number:  

Actor\_LocationCard  
Actor\_Talorn  
Actor\_AllShips3  
Actor\_AllShips2  
Actor\_AllShips  
Actor\_Bentusi  
Actor\_Chimera  
Actor\_Keeper  
Actor\_Makaan  
Actor\_FleetCommand  
Actor\_FleetIntel  

**\<sText\>:** the text you want to be displayed; it can be a quoted string or the index of a localised string.  
**\<fTime\>:** the time in seconds that the subtitle should remain on the screen.

  
**Scope**  

- [Gamerule](ScopeGameType)

  
**Related Pages:**  

[addTheme](FunctionaddTheme)

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
