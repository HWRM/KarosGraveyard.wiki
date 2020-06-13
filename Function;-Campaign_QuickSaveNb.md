**Campaign_QuickSaveNb(\<iId\>, \<sDescription\>)**  
  
#### Description

Autosaves a campaign.

  
#### Example

`local saveId = 1 Campaign_QuickSaveNb(saveId, "M01 %d Mission Start")`  
Note: the output, in the example above, would be "AutoSave_M01 1 Mission Start".

  
#### Arguments

**\<sDescription\>**: raw string or localization ID.  
**\<iId\>**: if the description contains the string "%d" somewhere within it, then \<iId\> will be inserted in the place of "%d".

  
#### Notes

Only works in Campaign mode.  
A "game saved" message will be displayed on the screen.  
The string "Autosave_" will be always be appended to the beginning of the description.

  
#### Scope
  
**Discussion:**  

- [function help](http://web.archive.org/web/http://forums.relicnews.com/archive/index.php?t-24533.html)

  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
