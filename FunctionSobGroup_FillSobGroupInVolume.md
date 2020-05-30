Homeworld 2 : [FunctionSobGroup\_FillSobGroupInVolume](FunctionSobGroup_FillSobGroupInVolume.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_FillSobGroupInVolume(\<sSobGroupOutName\>, \<sSobGroupName\>, \<sVolumeName\>)**  
  
**Description**  

Returns true if any ship in \<sSobGroupName\> is inside \<sVolumeName\>, and false if all ships in \<sSobGroupName\> are outside of \<sVolumeName\>.  
Fills \<sSobGroupOutName\> with all squadrons in \<sSobGroupName\> that are inside \<sVolumeName\>.  
Note: \<sSobGroupOutName\> is automatically cleared each time the function is executed, prior to being filled again.  
Note: docked ships are put into \<sSobGroupOutName\> if the carrier they're docked with is inside the volume.  
Note: \<sSobGroupOutName\> must already have been created before this function may be called.

  
**Example**  

`if (SobGroup_FillSobGroupInVolume("shipsInVolume", "WaveOne_Gate_1b", "vol_WaveOne_Gate_1_B") == 1) then`  

`... code ...`  

`end`

  
**Arguments**  

**\<sSobGroupName\>**: the sobGroup containing the ships to test.  
**\<sVolumeName\>**: the name of the volume.  
**\<sSobGroupOutName\>**: the sobGroup in which ships passing the condition are placed.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Gametype Scope](ScopeGameType.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionSobGroup_FillSobGroupInVolume?show_comments=0)\]

Edited (it returns true even if only one ships is in volume) and completed (re the filling part).

\-- [SunTzu](SunTzu.html) (2005-12-26 15:11:39)

Slight grammar and formatting fixes.

\-- 0-3pool107-112.nas29.houston4.tx.us.da.qwest.net (2006-01-09 23:17:56)

[Page History](http://wiki.hw2.info/FunctionSobGroup_FillSobGroupInVolume/history "Click to view recent edits to this page") :: [2006-02-01 05:30:04](http://wiki.hw2.info/FunctionSobGroup_FillSobGroupInVolume/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_FillSobGroupInVolume/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0952 seconds
