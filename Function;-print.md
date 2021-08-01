**print (\<[Element1](Element1)\>, \<[Element2](Element2)\>, ...)**  
  
#### Description
*(from [LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1))*:

> "Receives any number of arguments, and prints their values using the strings returned by [tostring](Function;-tostring). This function is not intended for formatted output, but only as a quick way to show a value, for instance for debugging. See Section 6.4 for functions for formatted output."

Note that although print can handle any type of argument, Lua string concatenation cannot.
  
#### Example

```lua
local t = {};
local n = 10;
local s = "hey";
print(t, n, s);
-- example output:
table: 0x559de0441ed0   10      hey
```

String concatenation will not work with values such as nil, so be careful when constructing strings to print:

```lua
local val; -- val = nil
if (random() < 0.5) then -- 50/50 chance
  val = 1;
end
print("val is: " .. val); -- will error if val is `nil`
print("val is: " .. (val or "nil")); -- ok
  
#### Arguments

**\<[Element1](Element1)\>** to **\<[ElementN](ElementN)\>**: the elements to print. (may be any type of object; typically a string or string variable)

  
#### Related Functions

[Function Reference](Function-Reference)

[tostring](Function;-tostring)

[LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
