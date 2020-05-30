Homeworld 2 : [FunctionShowLevelVolumes](FunctionShowLevelVolumes.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**ShowLevelVolumes(\<iFlag\>)**  
  
**Description**  

Shows all volumes in the game (from the .level file or created at runtime), by means of wire meshes.

  
**Example**  

In autoexec.lua, add the following:  
  

    function ShowVolumes()
        ShowLevelVolumes(1)
        Rule_Remove("ShowVolumes")
    end
    Rule_AddInterval("ShowVolumes",5)

  
**Arguments**  

**\<iFlag\>**: 0 = not visible, 1 = visible

  
**Notes**  

  - only works in autoexec.lua

  
**Related Functions:**  

[addSphere](FunctionaddSphere.html)

[Volume\_AddSphere](FunctionVolume_AddSphere.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionShowLevelVolumes?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionShowLevelVolumes/history "Click to view recent edits to this page") :: [2004-02-19 18:08:46](http://wiki.hw2.info/FunctionShowLevelVolumes/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionShowLevelVolumes/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [NickersonM](NickersonM.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0764 seconds
