### `globals(tTable)`
  
#### Description

*(from [LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1))*:

> "Returns the current table of globals. If the argument \<tTable\> is given, then it also sets this table as the table of globals."

  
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
