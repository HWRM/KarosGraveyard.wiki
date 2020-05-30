Homeworld 2 : [ScopeMadstate](ScopeMadstate.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**\<sShipName\>\_\<sState\>\_\<sEvent\>** *(Information taken from HW2\_Madstate.pdf)*  
  
**ShipNames**  

  - These must be the same as the names of the .ship files, but in all-caps.

  
**States**  

  - Normal Called when a ship is created.
  - Open Called when a ship is in its open or "deployed" state.
  - Closed Called when ships are no longer open or "deployed".
  - CodeRed Called when a ship tries to fire its weapons.
  - CodeGreen Called when a ship is finished firing its weapons (there�s a delay before this is called)
  - ResourceStart The ship is about to start resourcing, this is called when it starts to get in position.
  - ResourceDo The ship is in latch position and harvesting.
  - ResourceEnd The ship has launched from the resource and is about to head back.
  - RepairStart The ship is about to get in position to repair something.
  - RepairDo The ship is in position and is starting to repair.
  - RepairEnd The ship has finished repairs.
  - DockPathOpen The animation linked dock path (set in the hod file) has been booked. The docking / launching ship will wait for this state to be set.
  - DockPathClosed The animation linked dock path is now free.
  - Launched The ship is fully launched.
  - Docked The ship is on the final approach for docking.
  - DefenseFieldActivate The defense field is trying to activate, the game logic will not start until this state is set.
  - DefenseFieldDeActivate The defense field is no longer active.
  - CloakFieldActivate Cloaking is trying to activate.
  - CloakFieldDeactivate Cloaking has stopped.
  - HyperspaceGateActivate Hyperspace gate is in position and trying to link with its pair.
  - HyperspaceGateDeActivate Hyperspace gate has delinked.
  - DoingFlightManeuver The ship is performing some kind of flight maneuver.
  - CaptureActive The ship has started to capture the target.
  - CaptureInActive The ship is not capturing anything.
  - NIS00 Called by the NIS.
  - NIS01 Called by the NIS.
  - NIS02 Called by the NIS.

  
**Events** (Information taken from HW2\_Madstate.pdf)  

  - OnSet Called when the specific state is set by the game code.
  - OnPause Called when the animation associated with the state pauses.
  - OnEnd Called when the animation associated with the state ends.

  

-----

  
[dofilepath](Functiondofilepath.html)  
[getAnimLength](http://wiki.hw2.info/FunctiongetAnimLength/edit "Create this page")  
[getLoopCount](FunctiongetLoopCount.html)  
[getPauseTime](FunctiongetPauseTime.html)  
[getState](FunctiongetState.html)  
[getTime](FunctiongetTime.html)  
[isAnimRunning](FunctionisAnimRunning.html)  
[pauseAnim](FunctionpauseAnim.html)  
[print](Functionprint.html)  
[setPauseTime](FunctionsetPauseTime.html)  
[setLoopCount](FunctionsetLoopCount.html)  
[setState](FunctionsetState.html)  
[setTime](FunctionsetTime.html)  
[startAnim](FunctionstartAnim.html)  
[startEffect](FunctionstartEffect.html)  
[startParamAnim](FunctionstartParamAnim.html)  
[stopAnim](FunctionstopAnim.html)  
[unpauseAnim](FunctionunpauseAnim.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/ScopeMadstate?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/ScopeMadstate/history "Click to view recent edits to this page") :: [2006-05-06 08:44:12](http://wiki.hw2.info/ScopeMadstate/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/ScopeMadstate/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1113 seconds
