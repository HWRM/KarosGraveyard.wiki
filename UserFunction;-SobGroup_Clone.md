### `SobGroup_Clone(sSourceGroup, sOutputGroup)`

By [Novaras (Fear)](https://github.com/Novaras)

#### Requires

- [SobGroup_Fresh](UserFunction;-SobGroup_Fresh)
  
#### Description

Creates and clears a new SobGroup named by `sOutputGroup` if provided (using [SobGroup_Fresh](UserFunction;-SobGroup_Fresh)). Otherwise, it will be named the same as `sSourceGroup`, but with `"-clone"` appended.

This new group contains all the members of the original group.

#### Example

```lua
-- string "cloned-group" is returned, and that SobGroup is equivalent to "original-group", but either can be modified independently
SobGroup_Clone("original-group", "cloned-group");

-- string "original-group-clone" is returned by default
SobGroup_Clone("original-group");
```

#### Definition

We could make use of [`SobGroup_Copy`](Function;-SobGroup_Copy), however for a fresh group it is equivalent to [`SobGroup_SobGroupAdd`](Function;-SobGroup_SobGroupAdd). 🤷‍♂️ 

```lua
--- Creates a new SobGroup, named with `new_name`, or '<original-name>-clone', if a new name is not provided for the group.
-- @param original string The original group
-- @param new_name string The name of the new SobGroup created
-- @return string
function SobGroup_Clone(original, new_name)
	new_name = new_name or (original .. "-clone");
	SobGroup_Fresh(new_name);
	SobGroup_SobGroupAdd(new_name, original);
	return new_name;
end
```

#### Arguments

| **Param**       | **Type** | **Description**               |
|-----------------|----------|-------------------------------|
| `sSourceGroup`  | `string` | The original SobGroup's name. |
| `sOutputGroup`  | `string` | The new, cloned group         |

#### Returns

| **Type** | **Description**                                                                                                            |
|----------|----------------------------------------------------------------------------------------------------------------------------|
| `string` | The name of the new SobGroup (as passed in). If no name was passed, is the name of original group with `"-copy"` appeneded.        |
  
#### Related Pages

- [User-created Functions](UserFunction-Reference)
- [Function Reference](Function-Reference)
- [`SobGroup_Create`](Function;-SobGroup_Create)
- [`SobGroup_Copy`](Function;-SobGroup_Copy)
- [`SobGroup_SobGroupAdd`](Function;-SobGroup_SobGroupAdd)
- [`SobGroup_Fresh`](UserFunction;-SobGroup_Fresh)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
