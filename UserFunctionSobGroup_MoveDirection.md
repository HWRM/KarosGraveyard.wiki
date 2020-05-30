Homeworld 2 : [UserFunctionSobGroup\_MoveDirection](UserFunctionSobGroup_MoveDirection.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_MoveDirection(\<sSobGroupName\>, \<fRotation\>, \<Distance\>, \<iPlayerIndex\>)**  
  
**Description**  

Here is a script to trigger a sobgroup to move a distance at a angle. Keeping the current spacing between ships.

  
**Example**  

`SobGroup_MoveDirection("sg_Fighter", 90, 3000, 0)`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<fRotation\>**: direction to travel in degrees.  
**\<Distance\>**: distance of travel  
**\<iPlayerIndex\>**: the index number of the player.

    function SobGroup_MoveDirection(Sobgroup, Angle, Distance, Player)
       
       local iNumberMove = SobGroup_SplitGroupReference("sg_Msplit", Sobgroup, Sobgroup, SobGroup_Count(Sobgroup))
        
        if iNumberMove >0 then
            for i = 1, iNumberMove do
                local mov_table = SobGroup_GetPosition("sg_Msplit"..i)
                mov_table[1] = Distance * sin(Angle) + mov_table[1]
                mov_table[3] = Distance * cos(Angle) + mov_table[3]
     
                Volume_AddSphere("vol_move"..li_Gindex, mov_table, 10)
                SobGroup_Move(Player, "sg_Msplit"..i, "vol_move"..li_Gindex)
                li_Gindex = li_Gindex + 1
            end
        end
    end

  
  
Note needs [Apollyon470s](http://wiki.hw2.info/Apollyon470s/edit "Create this page") [SobGroup\_SplitGroupReference](UserFunctionSobGroup_SplitGroupReference.html) to work

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/UserFunctionSobGroup_MoveDirection?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionSobGroup_MoveDirection/history "Click to view recent edits to this page") :: [2007-05-27 15:50:33](http://wiki.hw2.info/UserFunctionSobGroup_MoveDirection/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionSobGroup_MoveDirection/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [Mostly\_harmless](http://wiki.hw2.info/Mostly_harmless/edit "Create this page") :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0835 seconds
