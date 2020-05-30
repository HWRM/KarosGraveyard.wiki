Homeworld 2 : [FunctionEventPointer\_AddSubSystemFromSobGroup](FunctionEventPointer_AddSubSystemFromSobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**EventPointer\_AddSubSystemFromSobGroup(\<sSubSystemType\>, \<sSobGroupName\>, \<iColour\>, \<fRadius\>)**  
  
**Description**  

Displays an event pointer around the first subsystem of \<sSubSystemType\> in the lead ship of \<sSobGroupName\> and returns a pointer index.

  
**Example**  

`pointerID = EventPointer_AddSubSystemFromSobGroup( "FighterProduction", "Mothership", HW2_rgb( 230, 230, 230), 0)`

  
**Arguments**  

**\<sSubSystemName\>**: the subsystem type to point to (as defined with NewSubSystemType.typeString within the subsystem files).  
**\<sSobGroupName\>**: the sobgroup containing the subsystem.  
**\<iColour\>**: an integer representation of an RGB color code. Note: use the [HW2\_rgb](FunctionHW2_rgb.html) function to convert standard RGB color values (ranging from 0 to 255) to the required integer.  
**\<fRadius\>**: in meters. If set to 0, the bounding radius will be used, instead.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[HW2\_rgb](FunctionHW2_rgb.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionEventPointer_AddSubSystemFromSobGroup?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionEventPointer_AddSubSystemFromSobGroup/history "Click to view recent edits to this page") :: [2006-03-07 07:28:22](http://wiki.hw2.info/FunctionEventPointer_AddSubSystemFromSobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionEventPointer_AddSubSystemFromSobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0575 seconds
