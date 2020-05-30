Homeworld 2 : [FunctionSobGroup\_FollowPath](FunctionSobGroup_FollowPath.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_FollowPath(\<sSobGroupName\>, \<sPathName\>, \<bForward\>, \<bLoop\>, \<bAttackMove\>)**  
  
**Description**  

Makes all squadrons in \<sSobGroupName\> follow \<sPathName\>.  
Each squadron will try and find the closest waypoint that lies along the path.

  
**Example**  

`SobGroup_FollowPath("Vgr_Carrier_Patrolling", "path_CarrierPatrol", 1, 1, 0)`

  
**Arguments**  

**\<sPathName\>**: created using [addPath](FunctionaddPath.html).  
**\<bForward\>**: the direction in which each squadron will follow the path. 1 = forward, 0 = reverse.  
**\<bLoop\>**: if 1, then the squadrons will loop back to the start point once they finish following the path. If 0, they will return to their original position.  
**\<bAttackMove\>**: if 1, then the squadrons will break off in order to attack anything that they encounter (as if they were on aggressive tactics).

  
**Scope**  
  
  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_FollowPath?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_FollowPath/history "Click to view recent edits to this page") :: [2006-12-31 11:12:04](http://wiki.hw2.info/FunctionSobGroup_FollowPath/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_FollowPath/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0708 seconds
