Homeworld 2 : [FunctionFX\_PlayEffect](FunctionFX_PlayEffect.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**FX\_PlayEffect(\<sEffectName\>, \<sVolumeName\>, \<fScale\>)**  
  
**Description**  

This command is used to display an effect at a particular location.  
Returns the ID of the effect which can be stopped with [FX\_StopEffect](FunctionFX_StopEffect.html).

  
**Example**  

If you want to trigger a large capital ship explosion ("dmg\_capital\_explosion\_large.lua") at a point defined in a ".level" file as "ExplodePoint" with a scale of 5 times normal size the command would be:  
`FX_PlayEffect( "dmg_capital_explosion_large", "ExplodePoint", 5 )`

  
**Arguments**  

**\<sEffectName\>**: the name of the effect you want to display. It must match a file name in data:art/fx/ directory.  
**\<sVolumeName\>** or **\<sSobGroupName\>**: the name of the volume or sobgroup at which the effect is to appear.  
**\<fScale\>**: a decimal number that sets the scale of the effect. Larger values increase the size of the effect.

  
**Scope**  

  - [Event](ScopeEvent.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionFX_PlayEffect?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionFX_PlayEffect/history "Click to view recent edits to this page") :: [2006-09-15 05:17:45](http://wiki.hw2.info/FunctionFX_PlayEffect/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionFX_PlayEffect/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0909 seconds
