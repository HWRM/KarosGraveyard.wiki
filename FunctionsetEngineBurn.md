Homeworld 2 : [FunctionsetEngineBurn](FunctionsetEngineBurn.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setEngineBurn(\<rNewObjectType\>, \<iSparksPerPath\>, \<fSpeedLow\>, \<fSpeedHigh\>, \<fSparkSize\>, \<fSpeedSparkSize\>, \<fFlareMin\>, \<fFlarePos\>, \<fFlareSize\>)**  
  
**Description**  

Controls the flare for small craft and missiles.  
This graphic seems to be accomplished entirely out of one round effect repeated in the below fashon.

  

This is made up of:  
One Flare of 'Flaresize' at '[FlarePos](http://wiki.hw2.info/FlarePos/edit "Create this page")' from the engine nozzle in the .Hod. '[FlareMin](http://wiki.hw2.info/FlareMin/edit "Create this page")' remains unknown.

  

And,

  

A jet; comprised of a number of sparks that reduce in Alpha/size with distance.  
This is made of '[SparksPerPath](http://wiki.hw2.info/SparksPerPath/edit "Create this page")' sparks of '[SparkSize](http://wiki.hw2.info/SparkSize/edit "Create this page")' diameter, with a pulse of '[SpeedSparkSize](http://wiki.hw2.info/SpeedSparkSize/edit "Create this page")' diameter traveling away from the source of the jet.

  

Note that a Spark and a Flare are the same graphic.  
Note that Speedlow and Speedhigh control the opacity of the primary flare as well.

  

Somebody update and show what [FlareMin](http://wiki.hw2.info/FlareMin/edit "Create this page") is\!

  
**Example**  

`setEngineBurn(NewShipType, 15, 0.5,1, 15, 0, 0.7, 0.1, 25)`

  
**Arguments**  

**\<rNewObjectType\>**: [NewShipType](NewShipType.html) or [NewMissileType](http://wiki.hw2.info/NewMissileType/edit "Create this page").  
**\<iSparksPerPath\>**: Number of flares to make the jet out of.  
**\<fSpeedLow\>**: Opacity of Jet when using Thrusters.  
**\<fSpeedHigh\>**: Opacity of Jet when using Main Engines.  
**\<fSparkSize\>**: Diameter of the flares defined by 'sparksperpath'  
**\<fSpeedSparkSize\>**: Diameter of pulse traveling down Jet. This is a Multiple of '[SparkSize](http://wiki.hw2.info/SparkSize/edit "Create this page")' so 1.1 would be 10% larger.  
**\<fFlareMin\>**: Cannot find any effect from changing this across wide variety of tests. \*unknown\*  
**\<fFlarePos\>**: Offset distance from engine nozzle in Hod file. Must be greater qual to zero.  
**\<fFlareSize\>**: Diameter of Static flare. This serves as the 'corona' of the jet.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionsetEngineBurn?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionsetEngineBurn/history "Click to view recent edits to this page") :: [2005-08-12 20:59:51](http://wiki.hw2.info/FunctionsetEngineBurn/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetEngineBurn/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ToxicFrog](ToxicFrog.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1035 seconds
