Homeworld 2 : [FunctionFX\_StartEvent](FunctionFX_StartEvent.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**FX\_StartEvent(\<sSobGroupName\>, \<sEventName\>)**  
  
**Description**  

This command is used to trigger animation/FX events stored in ship ".event" files. The effect can be stopped with [FX\_StopEvent](FunctionFX_StopEvent.html)

  
**Example**  

If you want to trigger the Balcora Gate hyperspace effect seen on level 13 of the HW2 campaign, then the following is all that is required.  
`FX_StartEvent( "Gate", "Hyperspace" )`  
Where Gate is the name of a SOB containing a Balcora Gate model.

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup containing the ships whose events you want to trigger.  
**\<sEventName\>**: the name of the event you wish to start.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Effect Functions](http://wiki.hw2.info/ScopeEffect/edit "Create this page")

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionFX_StartEvent?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionFX_StartEvent/history "Click to view recent edits to this page") :: [2006-09-15 05:31:33](http://wiki.hw2.info/FunctionFX_StartEvent/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionFX_StartEvent/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0678 seconds
