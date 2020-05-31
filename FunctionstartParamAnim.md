**Homeworld Remastered Karos Graveyard** : [FunctionstartParamAnim](FunctionstartParamAnim)

**startParamAnim(\<sShipName\>, \<sAnimName\>, \<sParam\>)**  
  
**Description**  

Starts a parameterized mesh animation. A parameterized animation is an animation where the time is specified by a parameter which ranges from 0..1. Will not re-start an animation if already running. An assert will be generated if animation not found.  
Returns nothing

  
**Example**  

`  `

  
**Arguments**  

**\<sShipName\>**: Sob\* Passed from game  
**\<sAnimName\>**: string Name of mesh animation from ".mad" file.  
**\<sParam\>**: string Name of parameter. �[HorizontalRotation](HorizontalRotation)� and �[VerticalRotation](VerticalRotation)� are built-in animations that determine the rotation based on the ship's rotational thrust, similar to how the engine glow is parameterized.

  
**Scope**  

- [Madstate](ScopeMadstate)

  
**Related Pages:**  

[Function Reference](FunctionReference)

[HW2\_MadState.pdf](http://web.archive.org/*/hw2_madstate.pdf/)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
