**Homeworld Remastered Karos Graveyard** : [Functionassert](Functionassert)

**assert(\<vVariable\> \[, \<sMessage\>\])**  
  
**Description** *(from [LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1))*  

*"Issues an 'assertion failed\!' error when its argument \<vVariable\> is **nil**. This function is equivalent to the following Lua function:"*

    function assert (v, m)
        if not v then
            m = m or ""
            error("assertion failed!  " .. m)
        end
    end

  
**Example**  

`  `

  
**Arguments**  

**\<vVariable\>**: any declared variable.  
**\<sMessage\>**: optional message to print. The message 'assertion failed\!' is used by default.

  
**Related Functions**  

[Function Reference](FunctionReference)

[LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
