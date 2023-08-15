# Lua

- [Lua](#lua)
	- [Sandbox](#sandbox)
	- [Language](#language)
		- [Variables](#variables)
			- [Upvalues](#upvalues)
		- [Types](#types)
			- [`string`](#string)
			- [`number`](#number)
			- [`table`](#table)
			- [`function`](#function)
			- [`nil`](#nil)
			- [`userdata`](#userdata)
	- [Importing Scripts](#importing-scripts)
	- [Scripting for HWRM](#scripting-for-hwrm)


**Scripts for HWRM are written in [Lua 4.1](https://www.lua.org/manual/4.0/manual.html).**

💡 One of the main headaches is that the majority of Lua documentation online today is for Lua 5.x, and even the scant few Lua 4.x resources out there will be slightly inaccurate as HWRM does not allow you to use every part of the Lua language, just a subset.

The overwhelming majority of moddable files for HWRM are _Lua_ scripts. This includes:

- scripts with `.lua` extensions, like `deathmatch.lua`
- ship definition files with `.ship` extensions, like `hgn_interceptor.ship`
- missile definition files with `.miss` extensions, like `hgn_longrangetorpedo.miss`
- weapon definition files with `.wepn` extensions, like `hgn_kineticautogun.wepn`

There are others, but the main takeaway is that almost every file is actually a Lua script (with major exceptions like `.hod` files etc.).

## Sandbox

You can [set up a Lua sandbox](Tutorial;-Creating-a-Lua-4-sandbox-environment) outside of HWRM. This can help with learning the language itself, as you don't need to understand how to invoke a script somehow ingame, nor do you need to continually restart the game to test a script.

## Language

Lua is a **interpreted scripting language**. This means it is read on the fly by the game engine during the game's execution as needed, possibly many times.

### Variables

Lua variables are _dynamically typed_, meaning the type of the variable is just the type of the value its been assigned:

```lua
x = 10; -- x is a 'number' type
x = 'hello'; -- x is now a 'string' type
```

You can see that there is no restriction on changing the type a variable holds. This is very flexible, but can lead to subtle bugs, so be cautious about assigning new values to existing variables.

Variables may also be _scoped_ using the `local` keyword:

```lua
x = 10;

function f()
  local x = 20;
  print(x); -- 20
end

print(x); -- 10
```

Note that, if a variable is defined more than once, the _most local_ version of that variable is used. This concept is called 'shadowing'.

A variable marked `local` will only be visible to the current 'scope', which begins and ends within a block. A block is
- a 'chunk', which is typically the entire contents of a script file
- a function:
```lua
function f() -- block begins
end -- block ends
```
- an explicit block using `do` and `end`:
```lua
do -- block begins
end -- block ends
```

Blocks may be nested within other blocks.

**💡 You should _always_ prefer to keep your variables as well-scoped as possible. This means using `local` wherever you can! Having tons of variables all sitting in the same global scope will lead to many hard-to-track bugs.**

#### Upvalues

Lua 4 is somewhat annoying with 'upvalues', which is just a term describing scoped variables from outside the current scope. In most languages, variables from outer scopes are naturally captured:

```js
const x = 10;
console.log(x); // 10

const f = () => {
  console.log(x); // 10
}

f();
```

In Lua 4 however, you must manually indicate that you are capturing an upvalue with the `%` syntax:

```lua
local x = 10;

print(x); -- 10

function f()
  print(x); -- error, x is not defined in this scope
  print(%x); -- ok
end
f();
```

You can also _only_ grab upvals from the immediately surrounding scope:

```lua
local x = 10;

local f = function()
  print(%x); -- ok

  local g = function()
    print(%x); -- x is not available in immediately surrounding scope
  end
end
```

Lua _also_ doesn't let you chain this operator, i.e `%%x` is not valid. You must _manually_ lift these variables the whole way:

```lua
local x = 10;

local f = function()
  local x = %x; -- lift it once
  print(x); -- ok

  local g = function()
    print(%x); -- and twice
  end
end
```

### Types

Lua comes with a predefined set of _'primitive types'_:

#### `string`

A string is an immutable 'string' of characters:

```lua
s = "hello world";
```

String can be multiline:

```lua
s = [[ This is a
       multi-line string! ]];
```

Strings can be appended to eachother:

```lua
n = 10;
s = "value of n is currently " .. tostring(n) .. "!"; -- "value of n is currently 10!"
```

You can 'cast' any value to a string type using [`tostring`](Function;-tostring):

```lua
nil_type;
num_type = 10;
tbl_type = {};
fn_type = function() end

tostring(nil_type); -- 'nil'
tostring(num_type); -- '10'
tostring(tbl_type); -- 'Table: <table pointer address>'
tostring(fn_type);  -- 'Function: <function pointer address>'
```

There are many stock functions for string manipulation. These generally begin with `str`, like [`strsub`](Function;-strsub).

#### `number`

A double-precision [floating point number](https://www.freecodecamp.org/news/floating-point-definition/). Not much surprising about these. Most of the operations you might expect are available:

```lua
n = 10;
n = n + 20; -- addition
n = n - 100; -- subtraction
n = n * 2; -- multiplication
n = n / 5; -- division
n = n ^ 2; -- exponentiation
n = -n; -- negation
```

There are also some predefined math functions such as [`acos`](Function;-acos) and [`sqrt`](Function;-sqrt).

Strings may be cast directly to numbers so long as the Lua interpreter can make sense of the string as a number. The rule of thumb is to imagine the string contents as Lua code you would write otherwise:

```lua
s = "10.3";
ss = "ten point three";

n = s + 10; -- 20.3
n = ss + 10; -- error attempting to perform arithmetic on a string
```

The [`tonumber`](Function;-tonumber) function is a bit more verbose, but also perhaps clearer in intent:

```lua
-- `tonumber` is a slightly more expressive method
n = tonumber(s) + 10; -- 20.3
n = tonumber(ss) + 10; -- error

-- tonumber can also cast a number in a different base to base 10
n = tonumber("11", 12); -- 13, as 11 in base 12 is 13 in base 10
```

#### `table`

Tables are Lua's only data structure, and are just [associate arrays](https://brilliant.org/wiki/associative-arrays/) (key-value pairs).

❌ Many Lua resources will try to get you using the functions `pairs` and `ipairs`, as well as the `#` syntax for checking a table's length. None of these are defined in Lua4, much less in HWRM's flavour of the language. Use a basic for loop for iteration.

We can use tables primarily to store key-value pairs:

```lua
-- the syntax for key-value pairs in a table is
-- 1.: 'key = value,', i.e 'x = 10,'
-- 2.: [<stringifyable>] = value

t = {
  x = 10, -- 'x' is a string
  y = 20,
  z = "hi",
  ['hello!'] = 100,
  [9 + 10] = "twenty one", -- the number result of 9+10 can be cast to a string automatically
  t = {} -- you can omit the final comma if you wish
};

t['x']; -- 10
t['z']; -- 'hi'
t['a']; -- nil
t[19]; -- 'twenty one'
t['t']; -- 'Table: <memory address>'
```

You can access a table's **string** keys with 'dot notation' too:

```lua
t = {
  foo = "bar",
  ["hello"] = 20
};
t[20] = "???";

t.foo; -- "bar"
t.hello; -- 20
t.20; -- error: illegal syntax
```

You can cast values into strings if you want to use them as table keys:

```lua
n = 50;

t = {
  x = 10,
  ['y'] = 20,
  [n] = 30
};

t.x; -- 10
t.y; -- 20
t[50]; -- 30 (the value of n, 50, was used as the table key)
t[n]; -- 30
t.n; -- nil, the string 'n' is not used as the key
```

Table values may also be _unkeyed_, which causes Lua to automatically assign the value to an _index_ key instead:

```lua
t = {
  "hello", -- no key given, will be assigned to key 1
  45,
  50
};
t['x'] = 10; -- can't mix keyed and unkeyed in the same assignment

t['x']; -- 10
t[0]; -- nil
t[1]; -- 'hello'
t[2]; -- 45
t[3]; -- 50
```

💡 Keep in mind that Lua tables begin their indexing at `1`, rather than `0` as seen is almost any other language.

You can get the length of a table's _indexed_ keys using the [`getn`](Function;-getn) function:

```lua
t = {
  10,
  20,
  30
};
t['x'] = 1000;

getn(t); -- 3, the 'x' key is not 'indexed'
```

This function is fine, but not including keyed values in the 'length' of a table is somewhat confusing. You might define your own length calc function to avoid this odd design choice on Lua's part:

```lua
function tblLength(tbl)
  local len = 0;
  for _, _ in tbl do
    len = len + 1;
  end
  return len;
end

t = {
  10,
  20,
  30
};
t['x'] = 1000;

tblLength(t); -- 4
```

The key lookup must match the value and type exactly:

```lua
t = {
  10,
  20,
};
t['1'] = 500;

t[1]; -- 10
t['1']; -- 500
```

Iterating (looping) over a table's contents can be done in Lua 4 using the `for` syntax like so:

```lua
t = {
  "hello",
  45,
  50
};
t['x'] = 10;

for key, value in t do
  -- stuff...
end
```

When a table is used as a value, Lua instead returns the memory address of the table. This can be a little surprising:

```lua
t1 = {};

print(t1); -- something like 'table: 0x55b8a7287f80'

t2 = {};
-- so using a table as another table's key:
t1[t2] = 10; -- use this empty table as a key to the value 10
-- is the same as
t1["table: 0x55b8a7287f80"] = 10;

-- hence, this is nil (even though t2 is an empty table, so we might expect it to index the value 10):
t1[{}];
```

There are plenty of table manipulation functions out there, although Lua itself provides extremely little. Almost everything useful has been made by users. An example may be [`printTbl`](UserFunction;-printTbl). Many mods have their own custom table utils ([example](https://github.com/HW-PlayersPatch/Development/blob/master/2.3/scripts/lib/table_util.lua)).

You should also check out [this guide](Tutorial;-Lua-Tag-Methods) on Lua's tag method system, which can define custom behaviors for table operations like assignment and access.

#### `function`

Functions are reusable blocks of code (see [this short guide on functions](https://github.com/HWRM/KarosGraveyard/wiki/Tutorial;-Functions)).

#### `nil`

A special 'no-value' type; all variables are `nil` before being assigned some other value. `nil` will only ever equate to itself (`nil == nil`), and no other value.

A `nil` value is also the result of a boolean expression returning false (`1` is returned otherwise):

```lua
truthy = 10 == 10; -- 1
falsy = 10 == 20; -- nil
```

#### `userdata`

Userdata is a special 'custom' type which is defined by the calling C code (for HWRM modding, this is basically a black box). While it's a powerful tool for the authors of the runtime, as modders we have no capability of creating our own custom userdata types.

Userdata is also pretty rare, but appears here and there. For example, [`Player_GetName`](Function;-Player_GetName) returns a userdata type (which happens to be a wide char string). There is no way to _use_ this value unless there happens to be a stock function which can accept this type of userdata. In this case, wchar strings are accepted by [`Subtitle_Messagew`](Function;-Subtitle_Messagew) and a few others.

## Importing Scripts

To avoid all our Lua code being in one megalithic file, we can instead _import_ Lua from another file using [`dofilepath`](Function;-dofilepath) like so:

```lua
-- path/to/file_a.lua

function doSomething()
end
```

```lua
-- file_b.lua

dofilepath("path/to/file_a.lua"); -- relative to the running executable

doSomething(); -- doSomething is available after importing the file
```

Also of note is the [`doscanpath`](Function;-doscanpath) function, which will load all files from a directory according to a Lua pattern.

**❌ As previously noted, most other Lua resources will tell you to load files using functions like `dofile`, `require`, and others. None of these exist for HWRM's Lua 4 (except `dofile` which is occasionally available).**

## Scripting for HWRM

In general, the most time-consuming scripting will be non-trivial (i.e not something like simply defining a ship as seen in a `.ship` file). Perhaps you are writing [Rules](Dictionary;-GameRule) for a campaign script, or doing some fancy custom behavior for a ship using [customcode](Function;-addCustomCode). In all these cases, the primary concepts to understand are [Rules](Dictionary;-GameRule), [SobGroups](Dictionary;-SobGroup), [Players](Dictionary;-Player), and the stock function library (explore it here on Karos using the [search functionality](https://github.com/HWRM/KarosGraveyard/wiki/Tutorial;-Navigating-Karos-Wiki-(Search))).
