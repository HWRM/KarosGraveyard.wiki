# Functions

Functions are "self contained" modules of code that accomplish a specific task. Once a function is written, it can be used over and over and over again. Functions can be "called" from the inside of other functions.

'Pure' functions "take in" data, process it, and "return" a result, without doing anything else. A function which has one or more 'side effects' (perhaps like printing something to a log file in the background) are not 'pure'.

Scripts for HWRM need to make use of the predefined stock functions to do anything.

**💡 Make good use of the [wiki's search features](Tutorial;-Navigating-Karos-Wiki-(Search)) to find functions. Avoid the 'reference' pages, as these are not being maintained.**

There are maaany such functions, most of which are prefixed indicating their usage:

- `SobGroup_` functions deal with [SobGroups](Dictionary;-SobGroup)
- `Player_` functions deal with [Players](Dictionary;-Player)
- Several others, such as `Selection_` or `MainUI_`

Also included are a significant amount of Lua functions, such as `print`, `random`, `tostring`, and so on.

If you pass the wrong amount of arguments to a function, or they are of the wrong type(s), the running script will crash (the game will keep running just fine, only the script will break).

You can write your own functions of course:

```lua
-- custom function taking two arguments
function myFunction(arg1, arg2)
  -- using stock functions 'print' (to print to log) and 'tostring' (to convert args to strings if they arent already)
  print(tostring(arg1) .. ", " .. tostring(arg2));
end

-- call it
myFunction(10, "hello"); -- '10, hello' will appear in `HwRM.log`
```

#### See Also

- [First Steps](Tutorial;-First-Steps) for an introduction to modding in general.
- [Custom Coding](Tutorial;-Custom-Coding) for an introduction to custom scripting for ships