**SobGroup_SetHealth(\<sSobGroupName\>, \<iScope\>, \<iEnable>, \<sSubystemFilter>, \<iBaseChannel>, \<fBaseChannelValue>, \<fBaseChannel+1Value>, ...)**  
  
#### Description

#### Example
```lua
SobGroup_SetShaderValues("Player_Ships0",0,1,"*",0,1.0,1.0,power,0.25)
```
  
#### Arguments
**\<sSobGroupName\>:** the name of the sobgroup.  
**\<iScope\>:** integer from 0-15.
**\<iEnable\>:** 0/1 is enabled by default.
**\<sSubystemFilter\>:** "" for no subystems, "*" for all, "xxx" for named subsystem.
**\<iBaseChannel\>:** starting channel.
**\<fBaseChannelValue\>:** value for channel.
**\<fBaseChannel+1Value\>:** value for next channel.

#### Scope
- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages
- [Function Reference](Function-Reference)
- [addShaderProp](Function;-addShaderProp)
- [setShaderChannels](Function;-setShaderChannels)

## Comments