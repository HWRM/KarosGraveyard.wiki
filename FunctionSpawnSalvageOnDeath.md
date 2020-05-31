**Homeworld Remastered Karos Graveyard** : [FunctionSpawnSalvageOnDeath](FunctionSpawnSalvageOnDeath)

**SpawnSalvageOnDeath(..see Arguments..)**  
  
**Description**  
  
**Example**  

`SpawnSalvageOnDeath(NewShipType, "Slv_Chunk_Sml01", 50, 0.05, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.1, 100, -600, 0, 0, 0)`

  
**Arguments**  

Note: there are (sometimes rather severe) radomizations applied to all arguments - which is a good thing, but makes understanding and mapping them that much harder -[TheBlind](TheBlind)

  

1.  [NewShipType](NewShipType)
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

[Function Reference](FunctionReference)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
