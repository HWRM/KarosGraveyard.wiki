Homeworld 2 : [FunctionFX\_PlayEffectBetweenPoints](FunctionFX_PlayEffectBetweenPoints.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**FX\_PlayEffectBetweenPoints(\<sEffectName\>, \<sVolumeName1\>, \<sVolumeName2\>, \<fScale\>)**  
  
**Description**  

Spawns the given effect at a point between the two given points. Scales the effect by \<fScale\>. Returns the \<iIndex\> of the effect which can be used to stop it.  
Returns an index number.

  
**Example**  

`FX_PlayEffectBetweenPoints("pro_tech_beam_combo", "EffectPoint03", "EffectPoint01", 10)`

  
**Arguments**  

**\<sEffectName\>**: the name of the effect; must match a file name in data:art/fx/ directory  
**\<sVolumeName1\> and \<sVolumeName2\>**: the name of the volumes between which the effect is to appear.  
**\<fScale\>**: a float number that sets the scale of the effect. Larger values increase the size of the effect.

  
**Scope**  

  - [Event](ScopeEvent.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionFX_PlayEffectBetweenPoints?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionFX_PlayEffectBetweenPoints/history "Click to view recent edits to this page") :: [2006-09-15 05:26:17](http://wiki.hw2.info/FunctionFX_PlayEffectBetweenPoints/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionFX_PlayEffectBetweenPoints/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0757 seconds
