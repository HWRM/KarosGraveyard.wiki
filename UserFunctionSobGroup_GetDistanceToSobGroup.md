Homeworld 2 : [UserFunctionSobGroup\_GetDistanceToSobGroup](UserFunctionSobGroup_GetDistanceToSobGroup.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_GetDistanceToSobGroup(\<sg\_Group1\>, \<sg\_Group2\>)**  
This simple little function returns the distance between two sobGroups. It can be useful when you need to assess the relative distance of ships/squadrons with a given space object. -[SunTzu](SunTzu.html)  
  

\-- The function returns the distance between two sobGroups (as an integer); it returns nil if either of the sobGroups is empty  
\-- Arguments: \<sg\_Group1\> and \<sg\_Group2\>, names of the sobGroups  
function SobGroup\_GetDistanceToSobGroup(sg\_Group1, sg\_Group2)  
    if SobGroup\_Empty(sg\_Group1) == 0 and SobGroup\_Empty(sg\_Group2) == 0 then  
        local t\_position1 = SobGroup\_GetPosition(sg\_Group1)  
        local t\_position2 = SobGroup\_GetPosition(sg\_Group2)  
        local li\_distance = floor(sqrt((t\_position1\[1\] - t\_position2\[1\])\*(t\_position1\[1\] - t\_position2\[1\]) + (t\_position1\[2\] - t\_position2\[2\])\*(t\_position1\[2\] - t\_position2\[2\]) + (t\_position1\[3\] - t\_position2\[3\])\*(t\_position1\[3\] - t\_position2\[3\])))  
        return li\_distance  
    else  
        return nil  
    end  
end

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionSobGroup_GetDistanceToSobGroup?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionSobGroup_GetDistanceToSobGroup/history "Click to view recent edits to this page") :: [2006-09-01 13:17:19](http://wiki.hw2.info/UserFunctionSobGroup_GetDistanceToSobGroup/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionSobGroup_GetDistanceToSobGroup/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [SunTzu](SunTzu.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0790 seconds
