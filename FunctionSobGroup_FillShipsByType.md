Homeworld 2 : [FunctionSobGroup\_FillShipsByType](FunctionSobGroup_FillShipsByType.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_FillShipsByType(\<sSobGroupToFillName\>, \<sSobGroupName\>, \<sShipTypeName\>)**  
  
**Description**  

Fills \<sSobGroupToFillName\> with all ships of type \<sShipTypeName\> from \<sSobGroupName\>. Inactive ships (e.g., ships that are docked or in hyperspace) are taken into account by the function.  
Note: inactive ships are not considered if "Player\_Ships" is used, because it contains only active ships. -SunTzu

  
**Example**  

`SobGroup_FillShipsByType( "tempSobGroup", "Attackers", "Hgn_Interceptor" )`

  
**Arguments**  

**\<sSobGroupToFillName\>:** name of the sobGroup in which ships will be returned.  
**\<sSobgroupName\>:** name of the sobGroup whose ships are considered.  
**\<sShipTypeName\>:** type of the ships to be returned.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionSobGroup_FillShipsByType?show_comments=0)\]

Previous error re inactive/active ships now corrected. Player\_Ships won't fool me again \>:)

\-- [SunTzu](SunTzu.html) (2006-01-30 18:04:47)

[Page History](http://wiki.hw2.info/FunctionSobGroup_FillShipsByType/history "Click to view recent edits to this page") :: [2006-01-30 18:10:09](http://wiki.hw2.info/FunctionSobGroup_FillShipsByType/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_FillShipsByType/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0889 seconds
