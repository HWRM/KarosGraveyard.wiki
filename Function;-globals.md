### `globals(tTable)`
  
#### Description

*(from [LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1))*:

> "Returns the current table of globals. If the argument \<tTable\> is given, then it also sets this table as the table of globals."

This global table contains every available stock function for the scope in which you ran `globals`. As such it can be used to discover undocumented functions (for example a number were found already for [sobgroups](https://gist.github.com/Novaras/1e533fb71b97d677fbac36b9355c413f)).

#### Example

We can print this entire table using [`printTbl`](UserFunction;-printTbl):

```lua
-- print the full table of globals:
printTbl(globals(), "all globals");
```

#### Arguments

_None._
  
#### Related Functions

[Function Reference](Function-Reference)

[LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
