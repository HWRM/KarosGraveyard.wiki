**Homeworld Remastered Karos Graveyard** : [UserFunctionSobGroup\_ExitHyperSpaceDirection](UserFunctionSobGroup_ExitHyperSpaceDirection)

**SobGroup\_ExitHyperSpaceDirection(\<sSobGroupName\>, \<fRotation\>)**  
  
**Description**  

Here is a script to trigger a sobgroup to exit from hyperspace at a specific rotation on the z plane ( hw2 y plane). So 90 will point east.  
Same process as [SobGroup\_ExitHyperSpace](FunctionSobGroup_ExitHyperSpace).

  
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

  
  
Note needs [Apollyon470s](Apollyon470s) [SobGroup\_SplitGroupReference](UserFunctionSobGroup_SplitGroupReference) to work

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
