**SobGroup_ClearTumble(\<sSobGroupName\>)**

#### Description

Clears any tumble effect caused by [SobGroup_Tumble](https://github.com/HWRM/KarosGraveyard/wiki/Function;-SobGroup_Tumble).

#### Example

```lua
SobGroup_ClearTumble("my-group")
```

#### Arguments

| Arg             | Type     | Description                                                                               |
|-----------------|----------|-------------------------------------------------------------------------------------------|
| `sSobGroupName` | `string` | The name of the group to clear tumble effects from.                                       |

#### Related Pages

- [SobGroup_Tumble](https://github.com/HWRM/KarosGraveyard/wiki/Function;-SobGroup_Tumble)
- [FunctionReference](Function-Reference)

## Comments

Although this function exists, it's generally unnecessary to use if the target ships aren't tumbling too wildly, as calling `SobGroup_Tumble` does not prevent ships from moving/righting themselves.

## Page Status

- Updated Formatting? Initial
- Updated for HWRM? Initial
