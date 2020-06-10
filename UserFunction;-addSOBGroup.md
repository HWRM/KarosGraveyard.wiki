**addSOBGroup(\<sSobName\>, \<sShipName1\>, \<sShipName2\>, ... , \<sShipNameN\>)**  
  
#### Description

Creates the named sobgroup and adds the listed ships to it.  
A shortcut for the [createSOBGroup](Function;-createSOBGroup) and [addToSOBGroup](Function;-addToSOBGroup) functions. Uses the same syntax as the [addPath](Function;-addPath) function.

  
#### Example

`addSOBGroup("MyNewSOBGroup", "MyScout1", "MyScout2", "MyScout3", "MyScout4")`

  
#### Arguments

**\<sSobName\>**: the name of the sobgroup to create and add ships to.  
**\<sShipName1\>** to **\<sShipNameN\>**: the names of the ships to add to **\<sSobName\>**.

  
#### Definition

```lua
function addSOBGroup(sSobName, ...)
    createSOBGroup(sSobName)
    for i, iCount in arg do
        addToSOBGroup(iCount, sSobName)
    end
end
```

  
  
#### Related Pages

[User-created Functions](UserFunction-Reference)

[createSOBGroup](Function;-createSOBGroup)

[addToSOBGroup](Function;-addToSOBGroup)

[addPath](Function;-addPath)

## Comments

Nice and useful.

--SunTzu (2006-05-19 04:22:59)

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
