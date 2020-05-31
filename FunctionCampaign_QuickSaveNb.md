**Homeworld Remastered Karos Graveyard** : [FunctionCampaign\_QuickSaveNb](FunctionCampaign_QuickSaveNb)

**Campaign\_QuickSaveNb(\<iId\>, \<sDescription\>)**  
  
**Description**  

Autosaves a campaign.

  
**Example**  

`local saveId = 1 Campaign_QuickSaveNb(saveId, "M01 %d Mission Start")`  
Note: the output, in the example above, would be "AutoSave\_M01 1 Mission Start".

  
**Arguments**  

**\<sDescription\>**: raw string or localization ID.  
**\<iId\>**: if the description contains the string "%d" somewhere within it, then \<iId\> will be inserted in the place of "%d".

  
**Note**  

Only works in Campaign mode.  
A "game saved" message will be displayed on the screen.  
The string "Autosave\_" will be always be appended to the beginning of the description.

  
**Scope**  
  
**Discussion:**  

- [function help](http://web.archive.org/*/forums.relicnews.com/showthread.php?s=&threadid=24533)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
