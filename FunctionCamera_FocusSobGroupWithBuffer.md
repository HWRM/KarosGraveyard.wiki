Homeworld 2 : [FunctionCamera\_FocusSobGroupWithBuffer](FunctionCamera_FocusSobGroupWithBuffer.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Camera\_FocusSobGroupWithBuffer(\<sSobGroupName\>, \<fBufferDistance\>, \<fDistance\>, \<fTime\>)**  
  
**Description**  

Moves the camera to focus on the first ship of \<sSobGroupName\> at \<fDistance\>.  
Movement is instantaneous if the camera is already within \<fBufferDistance\> of the sobgroup; otherwise, movement takes \<fTime\> seconds to complete.

  
**Example**  

`Camera_FocusSobGroupWithBuffer( "Vaygr_MakaanMothership", 2000, 2000, 2 )`

  
**Arguments**  

**\<sSobGroupName\>**: the sob group to focus on.  
**\<fBufferDistance\>**: if the camera is already within that buffer, the time will not be taken into consideration.  
**\<fDistance\>**: the distance at which to focus.  
**\<fTime\>**: the time it will take to cover the distance.

  
**Related Pages:**  

[Gamerule](ScopeGameType.html)

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There is one comment on this page. \[[Display comment](http://wiki.hw2.info/FunctionCamera_FocusSobGroupWithBuffer?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionCamera_FocusSobGroupWithBuffer/history "Click to view recent edits to this page") :: [2006-04-10 12:59:06](http://wiki.hw2.info/FunctionCamera_FocusSobGroupWithBuffer/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionCamera_FocusSobGroupWithBuffer/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1392 seconds
