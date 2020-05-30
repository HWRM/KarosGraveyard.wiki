Homeworld 2 : [FunctionCamera\_Interpolate](FunctionCamera_Interpolate.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Camera\_Interpolate(\<sFromCameraPoint\>, \<sToCameraPoint\>, \<fTransitTime\>)**  
  
**Description**  

Interpolates between a pair of camera points created a level file with [addCamera](FunctionaddCamera.html).  
Use "here" for \<sFromCameraPoint\> in order to interpolate from the current camera position.

  
**Example**  

`Camera_Interpolate( "here", "Camera_Dreadnaught", 2)`

  
**Arguments**  

**\<sFromCameraPoint\>**: name of the first camera point (or "here" to start from the current position)  
**\<sToCameraPoint\>**: name of the second camera point  
**\<fTransitTime\>**: number of seconds for the camera movement

  
**Scope**  

  - [Event](ScopeEvent.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionCamera_Interpolate?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionCamera_Interpolate/history "Click to view recent edits to this page") :: [2006-04-10 12:52:27](http://wiki.hw2.info/FunctionCamera_Interpolate/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionCamera_Interpolate/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0781 seconds
