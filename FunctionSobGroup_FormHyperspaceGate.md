Homeworld 2 : [FunctionSobGroup\_FormHyperspaceGate](FunctionSobGroup_FormHyperspaceGate.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_FormHyperspaceGate(\<sGate1Name\>, \<sGate2Name\>)**  
  
**Description**  

Forms a hyperspace link between \<sGate1Name\> and \<sGate2Name\>.  
Note: the gates must already be deployed.  
Note: deployment does not cost any RU.  
Note: the linked gates remain independent sobGroups -- i.e., the order of the arguments used with the [SobGroup\_UseHyperspaceGate](FunctionSobGroup_UseHyperspaceGate.html) function determines *which* of the two gates is considered the entryway, and which is considered the exit.

  
**Example**  

`SobGroup_FormHyperspaceGate("WaveOne_Gate_3a", "WaveOne_Gate_3b")`

  
**Arguments**  

**\<sGate1Name\>, \<sGate2Name\>**: the names of the sobGroups containing the hyperspace gates.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SobGroup\_UseHyperspaceGate](FunctionSobGroup_UseHyperspaceGate.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_FormHyperspaceGate?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_FormHyperspaceGate/history "Click to view recent edits to this page") :: [2006-01-15 07:23:16](http://wiki.hw2.info/FunctionSobGroup_FormHyperspaceGate/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_FormHyperspaceGate/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0726 seconds
