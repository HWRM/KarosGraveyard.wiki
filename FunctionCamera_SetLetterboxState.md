Homeworld 2 : [FunctionCamera\_SetLetterboxState](FunctionCamera_SetLetterboxState.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Camera\_SetLetterboxState(\<bState\>, \<fNumSeconds\>)**  
  
**Description**  

Sets the letter box state. The UI, if active, stays there. Note: the only reason to use this rather than [Camera\_SetLetterboxStateNoUI](FunctionCamera_SetLetterboxStateNoUI.html) is to be able to display custom screens while the letterbox is on. In that case, elements of the UI like taskbars and RU counts must be disabled with [UI\_SetElementVisible](FunctionUI_SetElementVisible.html) and similar functions. --[SunTzu](SunTzu.html)

  
**Example**  

`Camera_SetLetterboxState(1, 2)`

  
**Arguments**  

**\<bState\>**: 0 = no letterbox; 1 = letterbox  
**\<fNumSeconds\>**: number of seconds for the letterbox to appear/disappear

  
**Scope**  

  - [Event](ScopeEvent.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionCamera_SetLetterboxState?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionCamera_SetLetterboxState/history "Click to view recent edits to this page") :: [2006-04-10 12:48:22](http://wiki.hw2.info/FunctionCamera_SetLetterboxState/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionCamera_SetLetterboxState/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0801 seconds
