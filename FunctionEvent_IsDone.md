Homeworld 2 : [FunctionEvent\_IsDone](FunctionEvent_IsDone.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Event\_IsDone(\<sEventName\>)**  
  
**Description**  

Returns true if the event \<sEventName\> has finished playing.  
Used in SP scripts to prevent two events from running simultaneously or to wait for the end of an event before adding a new rule.

  
**Example**  

`if  Event_IsDone("intelevent_beginharvesting")==1 then`  

`...code...`  

`end`

  
**Arguments**  

**\<sEventName\>:** the name of the event defined in the Events table.

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionEvent_IsDone?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionEvent_IsDone/history "Click to view recent edits to this page") :: [2006-09-09 21:28:32](http://wiki.hw2.info/FunctionEvent_IsDone/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionEvent_IsDone/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0777 seconds
