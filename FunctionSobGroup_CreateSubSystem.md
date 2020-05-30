Homeworld 2 : [FunctionSobGroup\_CreateSubSystem](FunctionSobGroup_CreateSubSystem.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_CreateSubSystem(\<sSobGroupName\>, \<sSubSystemNameOrType\>)**  
  
**Description:**  

Creates \<sSubSystemName\> on all the ships in \<sSobGroupName\>.

  
**Examples:**  

`SobGroup_CreateSubSystem("Mothership", "Hgn_MS_Module_Research")`  
`SobGroup_CreateSubSystem("EnemyCarrier", "FighterProduction")`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup in which subsystems are built  
**\<sSubSystemNameOrType\>**: this can be either the full name of a subsystem (see first example) or the generic type of the subsystem (as defined with NewSubSystemType.typeString within .subs files). The following types are available: "FighterProduction", "CorvetteProduction", "FrigateProduction", "CapShipProduction", "AdvancedArray", "CloakGenerator", "Hyperspace", "HyperspaceInhibitor", "PlatformProduction", "Research", "AdvancedResearch", "CloakSensor", "HyperspaceSensor".

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_CreateSubSystem?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_CreateSubSystem/history "Click to view recent edits to this page") :: [2006-03-07 16:44:14](http://wiki.hw2.info/FunctionSobGroup_CreateSubSystem/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_CreateSubSystem/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0775 seconds
