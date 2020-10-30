**SobGroup_FillSubstract(\<sSobGroupReturnName\>, \<sSourceGroup\>, \<sSubtractGroup\>)**  
  
#### Description

Yes, by 'substract', they mean 'subtract'. 🤷

Fills \<sSobGroupReturnName\> with the remainder obtained after subtracting \<sSobGroupName2\> from \<sSobGroupName1\> (e.g., if \<sSobGroupName1\> contains A, B, and C, and \<sSobGroupName2\> contains B, then \<sSobGroupReturnName\> will contain only A and C).

  
#### Example

```lua
-- fills `"my_group"` with all the ships in `"Player_Ships0"` sans those in `"my-other-group"`
SobGroup_FillSubstract("my_group", "Player_Ships0", "my-other-group")
```

  
#### Arguments
  
  
#### Scope
  
  
#### Related Pages

[Function Reference](Function-Reference)

[SCAR (SCripting at Relic) Reference](SCAR)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
