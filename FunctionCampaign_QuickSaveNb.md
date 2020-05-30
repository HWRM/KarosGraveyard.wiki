Homeworld 2 : [FunctionCampaign\_QuickSaveNb](FunctionCampaign_QuickSaveNb.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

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

  - [function help](http://forums.relicnews.com/showthread.php?s=&threadid=24533)![http://forums.relicnews.com/showthread.php?s=\&threadid=24533](http://wiki.hw2.info/images/url.png)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are 2 comments on this page. \[[Display comments](http://wiki.hw2.info/FunctionCampaign_QuickSaveNb?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionCampaign_QuickSaveNb/history "Click to view recent edits to this page") :: [2004-02-25 14:09:22](http://wiki.hw2.info/FunctionCampaign_QuickSaveNb/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionCampaign_QuickSaveNb/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0690 seconds
