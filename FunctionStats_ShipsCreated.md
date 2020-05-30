Homeworld 2 : [FunctionStats\_ShipsCreated](FunctionStats_ShipsCreated.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Stats\_ShipsCreated(\<iPlayerIndex\>, \<iShipTypeNumber\>)**  
  
**Description**  

Returns the number of ships of type \<iShipTypeNumber\> ever created/built by player \<iPlayerIndex\>. The function seems to work with subsystems too.  
It's used in Mission 1 to determine when you've built Fighter Module and Interceptors/Bombers. [LuaDC](LuaDC.html) does not decompile it correctly. -[Grey\_Ghost](Grey_Ghost.html)

  
**Example**  

`Stats_ShipsCreated(g_playerID, GetShipId("Hgn_MS_Production_Fighter"))>=1`  
`Stats_ShipsCreated(g_playerID, GetShipId("Hgn_Interceptor"))>=5`

  
**Arguments**  

**\<iPlayerIndex\>:** the index number of the player.  
**\<iShipTypeNumber\>:** the index number of the ship type. It can be returned with [GetShipId](FunctionGetShipId.html)

  
**Scope**  

[GameType](GameType.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionStats_ShipsCreated?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionStats_ShipsCreated/history "Click to view recent edits to this page") :: [2006-09-14 17:15:26](http://wiki.hw2.info/FunctionStats_ShipsCreated/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionStats_ShipsCreated/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0833 seconds
