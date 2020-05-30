Homeworld 2 : [UserFunctionSobGroup\_ExitHyperSpaceDirection](UserFunctionSobGroup_ExitHyperSpaceDirection.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_ExitHyperSpaceDirection(\<sSobGroupName\>, \<fRotation\>)**  
  
**Description**  

Here is a script to trigger a sobgroup to exit from hyperspace at a specific rotation on the z plane ( hw2 y plane). So 90 will point east.  
Same process as [SobGroup\_ExitHyperSpace](FunctionSobGroup_ExitHyperSpace.html).

  
**Example**  

`SobGroup_ExitHyperSpaceDirection("sg_Fighter", 90)`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<fRotation\>**: direction to point in degrees.

  
**Definition**  

li\_Gindex = 0  
function SobGroup\_ExitHyperSpaceDirection(Sobgroup, Angle)  
     
   local iNumberHyper = SobGroup\_SplitGroupReference("sg\_Hsplit", Sobgroup, Sobgroup, SobGroup\_Count(Sobgroup))  
     
    if iNumberHyper \>0 then  
        for i = 1, iNumberHyper do  
            local hyp\_table = SobGroup\_GetPosition("sg\_Hsplit"..i)  
            hyp\_table\[1\] = 10 \* sin(Angle) + hyp\_table\[1\]  
            hyp\_table\[3\] = 10 \* cos(Angle) + hyp\_table\[3\]  
   
            Volume\_AddSphere("vol\_exit"..li\_Gindex, hyp\_table, 10)  
            SobGroup\_ExitHyperSpace("sg\_Hsplit"..i, "vol\_exit"..li\_Gindex)  
            li\_Gindex = li\_Gindex + 1  
        end  
    end  
end

  
  
Note needs [Apollyon470s](http://wiki.hw2.info/Apollyon470s/edit "Create this page") [SobGroup\_SplitGroupReference](UserFunctionSobGroup_SplitGroupReference.html) to work

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionSobGroup_ExitHyperSpaceDirection?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionSobGroup_ExitHyperSpaceDirection/history "Click to view recent edits to this page") :: [2007-04-27 11:17:10](http://wiki.hw2.info/UserFunctionSobGroup_ExitHyperSpaceDirection/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionSobGroup_ExitHyperSpaceDirection/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [Mostly\_harmless](http://wiki.hw2.info/Mostly_harmless/edit "Create this page") :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1126 seconds
