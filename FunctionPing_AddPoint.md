Homeworld 2 : [FunctionPing\_AddPoint](FunctionPing_AddPoint.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Ping\_AddPoint(\<sPingName\>, \<sTemplateName\>, \<sVolumeName\>)**  
  
**Description**  

Adds \<sPingName\> to \<sVolumeName\> using \<sTemplateName\>.  
Returns the index number of the ping for later use.

  
**Example**  

`ping_carrierExitPoint_id = Ping_AddPoint( ping_carrierExitPoint, "anomaly", "CarrierFleeSphere" )`

  
**Arguments**  

**\<sPingName\>**: can be a raw string or a localization ID.  
**\<sTemplateName\>**: the name of the ping's luaconfig table in "data/ui/pings/pings.lua". Valid templates are "objective", "anomaly", and "hyperspaceIn".  
**\<sVolumeName\>:** the name of the volume.

  
**Scope**  

  - [Gamerule](ScopeGameType.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionPing_AddPoint?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionPing_AddPoint/history "Click to view recent edits to this page") :: [2006-01-24 03:28:07](http://wiki.hw2.info/FunctionPing_AddPoint/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionPing_AddPoint/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0795 seconds
