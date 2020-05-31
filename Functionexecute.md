**Homeworld Remastered Karos Graveyard** : [Functionexecute](Functionexecute)

**execute(\<sCommand\>)**  
  
**Description** *(from [LUA 4 Manual: 6.5 System Facilities](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.5))*  

*"This function is equivalent to the C function **system**. It passes command to be executed by an operating system shell. It returns a status code, which is system-dependent."*

  
**Example**  

`execute("dir > dir.text")`  
This example will output the directory contents (from the DOS command "dir") to the file dir.text, which will be in the same folder as the homeworld2.exe (bin\\release).

  
**Arguments**  

**\<sCommand\>**: a string containing the command to execute.

  
**Related Functions**  

[Function Reference](FunctionReference)

[LUA 4 Manual: 6.5 System Facilities](http://web.archive.org/*/www.lua.org/manual/4.0/manual.html#6.5)

[MS DOS Commands](http://web.archive.org/*/www.computerhope.com/msdos.htm#02)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
