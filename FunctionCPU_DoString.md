Homeworld 2 : [FunctionCPU\_DoString](FunctionCPU_DoString.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**CPU\_DoString(\<iPlayerIndex\>, \<sStringToEvaluate\>)**  
  
**Description**  

Evaluates a string as a chunk, and applies it to a particular CPU player.  
Appears to allow all manner of AI functions & variable assignments to be called from within SP missions and gametypes.  
There are all sorts of commands you'd normally call in the AI LUAs; but this function lets you tinker with them in realtime.

  
**Example**  

`CPU_DoString(1,"Build(shipID)")`

  
**Arguments**  

**\<iPlayerIndex\>**: the index number of the CPU player.  
**\<sStringToEvaluate\>**: the string to evaluate.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionCPU_DoString?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionCPU_DoString/history "Click to view recent edits to this page") :: [2005-08-09 14:50:58](http://wiki.hw2.info/FunctionCPU_DoString/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionCPU_DoString/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1189 seconds
