**SobGroup_FillSubstract(\<sSobGroupOut\>, \<sSourceGroup\>, \<sSubtractGroup\>)**  
  
#### Description

Yes, by 'substract', they mean 'subtract'. 🤷

Fills \<sSobGroupOut\> with the remainder obtained after subtracting \<sSubstractGroup\> from \<sSourceGroup\> (e.g., if \<sSourceGroup\> contains A, B, and C, and \<sSubtractGroup\> contains B, then \<sSobGroupOut\> will contain only A and C).

  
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
