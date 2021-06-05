**SobGroup_Fresh(\<sSobGroupName\>)**

By [Novaras (Fear)](https://github.com/Novaras)
  
#### Description

Create `sSobGroupName` if it doesn't exist, and clears it if it does. Essentially, this function ensures you get an empty ('fresh') SobGroup.

#### Example

```lua
SobGroup_Fresh("example-group"); -- string "example-group" is returned, and that SobGroup is empty.
```

#### Definition

```lua
--- Creates a new sobgroup if one doesn't exist, then clears the group to ensure the group referenced by the return string is clear.
-- @param name [string] The name of the SobGroup to create/clear.
-- @return [string] The name provided
function SobGroup_Fresh(name)
	SobGroup_CreateIfNotExist(name);
	SobGroup_Clear(name);
	return name;
end
```

#### Arguments

| **Param**       | **Type** | **Description**            |
|-----------------|----------|----------------------------|
| `sSobGroupName` | `string` | The fresh SobGroup's name. |

#### Returns

| **Type** | **Description**                                     |
|----------|-----------------------------------------------------|
| `string` | The name of the freshened SobGroup (as passed in).  |
  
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
