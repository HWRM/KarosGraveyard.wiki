### `SobGroup_Fresh(group_name)`

By [Novaras](https://github.com/Novaras) aka [Fear](https://discordapp.com/users/159089740874776576)
  
#### Description

Create `group_name` if it doesn't exist, and clears it regardless. Essentially, this function ensures you get an empty ('fresh') SobGroup.

#### Example

```lua
local my_fresh_group = SobGroup_Fresh("example-group"); -- string "example-group" is returned, and that SobGroup is empty.
-- example usage
SobGroup_SobGroupAdd(my_fresh_group, "some-other-group");
print(my_fresh_group); -- "example-group"
```

#### Definition

```lua
--- Creates a new sobgroup if one doesn't exist, then clears the group to ensure the group referenced by the return string is clear.
---@param group_name string
---@return string
function SobGroup_Fresh(group_name)
	SobGroup_CreateIfNotExist(group_name);
	SobGroup_Clear(group_name);
	return group_name;
end
```

#### Arguments

| **Param**    | **Type** | **Description**            |
|--------------|----------|----------------------------|
| `group_name` | `string` | The fresh SobGroup's name. |

#### Returns

| **Type** | **Description**                                     |
|----------|-----------------------------------------------------|
| `string` | The name of the fresh SobGroup (as passed in).      |
  
#### Related Pages

- [User-created Functions](UserFunction-Reference)
- [Function Reference](Function-Reference)
- [`SobGroup_Create`](Function;-SobGroup_Create)
- [`SobGroup_CreateIfNotExist`](Function;-SobGroup_CreateIfNotExist)
- [`SobGroup_Clear`](Function;-SobGroup_Clear)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
