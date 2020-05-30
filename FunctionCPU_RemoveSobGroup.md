Homeworld 2 : [FunctionCPU\_RemoveSobGroup](FunctionCPU_RemoveSobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**CPU\_RemoveSobGroup(\<iPlayerIndex\>, \<sSobGroupName\>)**  
  
**Description**  

Removes the sobgroup \<sSobGroupName\> belonging to the CPU player \<iPlayerIndex\> from AI control.  
This makes it possible to issue scripted orders to a sobgroup without the AI overriding them, and without having call the [CPU\_Enable](FunctionCPU_Enable.html) function.  
Note: to restore AI control over a sobgroup, use the [CPU\_AddSobGroup](FunctionCPU_AddSobGroup.html) function.

  
**Example**  

`CPU_RemoveSobGroup(1, "V_Shipyard_Att_Bomb")`

  
**Arguments**  

**\<iPlayerIndex\>**: the index number of a CPU player.  
**\<sSobGroupName\>**: the name of the sobgroup.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[CPU\_AddSobGroup](FunctionCPU_AddSobGroup.html)

[CPU\_Enable](FunctionCPU_Enable.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionCPU_RemoveSobGroup?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionCPU_RemoveSobGroup/history "Click to view recent edits to this page") :: [2006-01-10 02:23:26](http://wiki.hw2.info/FunctionCPU_RemoveSobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionCPU_RemoveSobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0557 seconds
