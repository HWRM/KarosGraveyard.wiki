Homeworld 2 : [FunctionstartParamAnim](FunctionstartParamAnim.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**startParamAnim(\<sShipName\>, \<sAnimName\>, \<sParam\>)**  
  
**Description**  

Starts a parameterized mesh animation. A parameterized animation is an animation where the time is specified by a parameter which ranges from 0..1. Will not re-start an animation if already running. An assert will be generated if animation not found.  
Returns nothing

  
**Example**  

`  `

  
**Arguments**  

**\<sShipName\>**: Sob\* Passed from game  
**\<sAnimName\>**: string Name of mesh animation from ".mad" file.  
**\<sParam\>**: string Name of parameter. �[HorizontalRotation](http://wiki.hw2.info/HorizontalRotation/edit "Create this page")� and �[VerticalRotation](http://wiki.hw2.info/VerticalRotation/edit "Create this page")� are built-in animations that determine the rotation based on the ship's rotational thrust, similar to how the engine glow is parameterized.

  
**Scope**  

  - [Madstate](ScopeMadstate.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[HW2\_MadState.pdf](http://hw2_madstate.pdf/)![http://HW2\_MadState.pdf](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionstartParamAnim?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionstartParamAnim/history "Click to view recent edits to this page") :: [2004-02-23 03:57:17](http://wiki.hw2.info/FunctionstartParamAnim/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionstartParamAnim/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0735 seconds
