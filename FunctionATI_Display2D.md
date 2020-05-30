Homeworld 2 : [FunctionATI\_Display2D](FunctionATI_Display2D.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**ATI\_Display2D(\<sTemplateName\>, \<tRectangle\>, \<bVisibility\>)**  
  
**Description**  

Displays an ATI template using the current parameters.

  
**Example**  

`ATI_Display2D("progressTitle", TitleRect, 0)`

  
**Arguments**  

**\<sTemplateName\>:** the name of the template loaded using [ATI\_LoadTemplates](FunctionATI_LoadTemplates.html).  
**\<tRectangle\>**: a table containing four floats that define the ATI rectangle: x, y, w, h. Those are normalized screen coordinates from the bottom left corner (eg {0, 0, w, h} is bottom left and {1, 1, w, h} is top right)  
**\<bVisibility\>**: 0 = invisible, 1 = visible. This does not apply to the text displayed. Perhaps to the rectangle. Tests needed. -[SunTzu](SunTzu.html)

  
**Related Pages:**  

[ATI\_LoadTemplates](FunctionATI_LoadTemplates.html)

[Function Reference](FunctionReference.html)

[Gametype Scope](ScopeGameType.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionATI_Display2D?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionATI_Display2D/history "Click to view recent edits to this page") :: [2006-04-25 14:39:07](http://wiki.hw2.info/FunctionATI_Display2D/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionATI_Display2D/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0819 seconds
