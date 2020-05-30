Homeworld 2 : [FunctionHW2\_CreateEventPointerSubSystem](FunctionHW2_CreateEventPointerSubSystem.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**HW2\_CreateEventPointerSobGroup(\<sSubSystemType\>, \<sSobGroupName\>)**  
  
**Description:**  

Creates an event pointer to the specified subsystem on the lead ship of the specified sobgroup and returns a pointer index.  
Note: this function is defined in "data\\scripts\\scar\\scar\_util.lua". It is the same function as [AddSubSystemFromSobGroup](FunctionEventPointer_AddSubSystemFromSobGroup.html) with a predefined white colour.

  
**Example**  

`g_pointer_default = HW2_CreateEventPointerSubSystem( "FighterProduction", "Mothership" )`

  
**Arguments:**  

**\<sSubSystemType\>**: the type of the subsystem to point to (as defined with NewSubSystemType.typeString within the subsystem files)  
**\<sSobGroupName\>**: the name of the sobgroup containing the subsystem

  
**Related Pages**:  

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionHW2_CreateEventPointerSubSystem?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionHW2_CreateEventPointerSubSystem/history "Click to view recent edits to this page") :: [2006-03-07 07:29:16](http://wiki.hw2.info/FunctionHW2_CreateEventPointerSubSystem/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionHW2_CreateEventPointerSubSystem/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0773 seconds
