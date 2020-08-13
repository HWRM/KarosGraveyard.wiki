**SobGroup_FillShipsByIndexRange(\<sSobGroupOutName\>, \<sSobGroupName\>, \<fIndexBegin\>, \<fNumberOfShips\>)**

#### Description
Grab \<fNumberOfShips\> from \<sSobGroupName\>, start from \<fIndexBegin\>, and put them into \<sSobGroupOutName\>.

#### Example
```lua
local iShip=0
SobGroup_FillShipsByIndexRange(outGroup, inGroup, 0, 1)
while(SobGroup_Empty(outGroup)==0)do
    --do your job with outGroup
    SobGroup_Clear(outGroup)
    iShip=iShip+1
    SobGroup_FillShipsByIndexRange(outGroup, inGroup, iShip, 1)
end
```

#### Arguments
- **\<sSobGroupOutName\>**: the sobgroup that will be filled with.
- **\<sSobGroupName\>**: the sobgroup that will be grabbed from.  
- **\<fIndexBegin\>**: the first ship that will be grabbed. 
- **\<fNumberOfShips\>**: the number of ships that will be grabbed.
 
#### Related Pages
[Function Reference](Function-Reference)

## Comments

## Page Status
Updated Formatting? Initial
Updated for HWRM? Initial