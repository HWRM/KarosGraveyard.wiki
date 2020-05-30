Homeworld 2 : [FunctionSobGroup\_GetSquadronsInsideDustCloud](FunctionSobGroup_GetSquadronsInsideDustCloud.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_GetSquadronsInsideDustCloud(\<sSobGroupOutName\>, \<sDustCloudName\>, \<iPlayerIndex\>)**  
  
**Description**  

Fills \<sSobGroupName\> with the ships of \<iPlayerIndex\> that are inside \<sDustCloudName\>.  
Returns true if any squadrons from \<sSobGroupName\> are inside \<sDustCloudName\>.  
Note: \<sSobGroupName\> is not cleared automatically each time the function is called.  
Note: [SunTzu](SunTzu.html) wasn't able to get the function to return a boolean value.

  
**Example**  

`  `

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<sDustCloudName\>**: the name of the dust cloud.  
**\<iPlayerIndex\>**: the index number of the player.

  
**Related Pages:**  

  - [Function Reference](FunctionReference.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionSobGroup_GetSquadronsInsideDustCloud?show_comments=0)\]

It seems that the function rather fills \<sSobGroupName\> with the ships of \<iPlayerIndex\> that are inside \<sDustCloudName\> - [SunTzu](SunTzu.html)

\-- ASt-Lambert-153-1-19-238.w81-249.abo.wanadoo.fr (2005-09-27 17:55:46)

I think it does both. Updated.

\-- [MiKail](MiKail.html) (2005-10-08 10:00:25)

Nevermind, it *can't* do both.

\-- [MiKail](MiKail.html) (2005-10-08 10:03:24)

I've tested it again: 1) I couldn't get a boolean 2) it fills a sobgroup with colliding ships but fails to empty it each time it is executed (\!) 3) in conclusion, this function is not scripter-friendly ;D. Unless you tested it with different results, I'll update the page with this info.

\-- [SunTzu](SunTzu.html) (2005-12-26 14:56:05)

Can't edit this page for some reason :(.

\-- [MiKail](MiKail.html) (2006-04-23 01:58:40)

Problem is fixed :)

\-- [ThoughtProcess](ThoughtProcess.html) (2006-04-23 23:19:45)

Thanks :)

\-- [MiKail](MiKail.html) (2006-04-23 23:35:20)

[Page History](http://wiki.hw2.info/FunctionSobGroup_GetSquadronsInsideDustCloud/history "Click to view recent edits to this page") :: [2006-04-23 23:19:31](http://wiki.hw2.info/FunctionSobGroup_GetSquadronsInsideDustCloud/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_GetSquadronsInsideDustCloud/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1121 seconds
