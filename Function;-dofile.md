**dofile(\<sFileName\>)**  
  
#### Description
*(from [LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1))*  

*"Receives a file name, opens the named file, and executes its contents as a Lua chunk, or as pre-compiled chunks. When called without arguments, **dofile** executes the contents of the standard input (**stdin**). If there is any error executing the file, then **dofile** returns **nil**. Otherwise, it returns the values returned by the chunk, or a non-**nil** value if the chunk returns no values. It issues an error when called with a non-string argument."*

  
#### Example

`dofile("test_file.lua")`

  
#### Arguments

**\<sFileName\>**: the name of the file to execute as a Lua chunk. The path to the file is relative to the "Bin\Release" folder. Unlike the `dofilepath` function, `dofile` does not understand aliases such as "Data" or "Player".

  
#### Related Functions

[Function Reference](Function-Reference)

[LUA 4 Manual: 6.1 Basic Functions](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.1)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
