**Homeworld Remastered Karos Graveyard** : [FunctionsetWorldBoundsInner](FunctionsetWorldBoundsInner)

**setWorldBoundsInner(\<tPosition\>, \<tDimensions\>)**  
  
**Description**  

Sets the size of the playing field centered around \<tPosition\> to the size specified using \<tDimensions\>.  
Note: while it is possible for ships to *exist* outside the playing area, it is not possible to *move* a ship outside this area.  
The dimensions set by this function also affect the size of compass world plane in the sensors manager.

  
**Example**  

`setWorldBoundsInner({0, 0, 0,}, {30724.5, 30724.5, 30724.5,})`

  
**Arguments**  

**\<tPosition\>**: a table containing the center coordinates of the playing space.  
**\<tDimensions\>**: a table, or vector, containing the dimensions of the map along each axis.

  
**Related Pages:**  

[Function Reference](FunctionReference)

[Level Scope](ScopeLevel)

[setWorldBoundsOuter](FunctionsetWorldBoundsOuter)

# Comments

Y is the 'up' vector, and the order of the coordinates is XYZ.

\-- [MiKail](MiKail) (2006-02-01 05:42:18)

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
