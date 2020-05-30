Homeworld 2 : [FunctionPing\_AddDescription](FunctionPing_AddDescription.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Ping\_AddDescription(\<iPingIndex\>, \<iLineNum\>, \<sDescription\>)**  
  
**Description**  

Adds a description to a ping.

  
**Example**  

`Ping_AddDescription(ping_resource_operation_id, 0, "$40900")`

  
**Arguments**  

**\<iPingIndex\>:** the index number of the ping.  
**\<iLineNum\>:** the line number of the description. Note: the target drones in M01 are an example of a multiple-line ping description.  
**\<sDescription\>**: the text description of the ping. Can be a raw string or a localization ID.

  
**Scope**  

  - [Gamerule](ScopeGameType.html)

  
**Related Pages:**  

[Gamerule](ScopeGameType.html)

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionPing_AddDescription?show_comments=0)\]

iLineNum does mean "the line number of the description to add" :D  
line 0 is the upper line, line 1 the second one, and so on - the target drones in M01 are an example of multiple line ping description

\-- [SunTzu](SunTzu.html) (2005-11-22 16:44:27)

[Page History](http://wiki.hw2.info/FunctionPing_AddDescription/history "Click to view recent edits to this page") :: [2006-01-24 03:38:29](http://wiki.hw2.info/FunctionPing_AddDescription/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionPing_AddDescription/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0870 seconds
