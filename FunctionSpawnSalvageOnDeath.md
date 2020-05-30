Homeworld 2 : [FunctionSpawnSalvageOnDeath](FunctionSpawnSalvageOnDeath.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SpawnSalvageOnDeath(..see Arguments..)**  
  
**Description**  
  
**Example**  

`SpawnSalvageOnDeath(NewShipType, "Slv_Chunk_Sml01", 50, 0.05, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.1, 100, -600, 0, 0, 0)`

  
**Arguments**  

Note: there are (sometimes rather severe) radomizations applied to all arguments - which is a good thing, but makes understanding and mapping them that much harder -[TheBlind](TheBlind.html)

  

1.  [NewShipType](NewShipType.html)
2.  The type of resource/salvage.
3.  The number of chunks to spawn (integer).
4.  The percent of the total ship RU value. the total value governed by build cost and multiplier in tuning.lua / If all chunks don�t add up to 100% the engine will re-assign percentages evenly
5.  x-location
6.  y-location All locations relative to the spawning ship
7.  z-location
8.  random add to spawn location
9.  initial vertical direction (around x)
10. initial horizontal direction (around y)
11. unknown
12. unknown
13. initial x speed
14. initial y speed The chunk will use its build in thruster capability to slow down
15. initial z speed
16. cloud dispersion spawn multiple chunks under 2) to really see this in action, but works with single chunks as well
17. turns around port/starboard axis of spawning ship during dispertion (will slow down after dispersion is finished)
18. turns around top/bottom axis of spawning ship during dispertion (will slow down after dispersion is finished)
19. turns around aft/front axis of spawning ship during dispertion (will slow down after dispersion is finished)
20. initital random tumble modifier

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSpawnSalvageOnDeath?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSpawnSalvageOnDeath/history "Click to view recent edits to this page") :: [2005-07-12 20:12:20](http://wiki.hw2.info/FunctionSpawnSalvageOnDeath/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSpawnSalvageOnDeath/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [TheBlind](TheBlind.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0847 seconds
