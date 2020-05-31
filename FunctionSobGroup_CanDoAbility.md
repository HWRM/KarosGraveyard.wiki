**Homeworld Remastered Karos Graveyard** : [FunctionSobGroup\_CanDoAbility](FunctionSobGroup_CanDoAbility)

**SobGroup\_CanDoAbility(\<sSobGroupName\>, \<iAbility\>)**  
  
**Description**  

Returns true if any ship in \<sSobGroupName\> can perform the specified ability.  
Note: to activate an ability us [SobGroup\_AbilityActivate](FunctionSobGroup_AbilityActivate).

  
**Example**  

`if (SobGroup_CanDoAbility("V_Inf_Carrier", AB_Builder) == 1) then` ...code... `end`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<iAbility\>**: Valid abilities are:  

AB\_None AB\_Move AB\_Attack AB\_Guard AB\_Repair AB\_Cloak AB\_Harvest AB\_Mine AB\_Capture AB\_Dock AB\_AcceptDocking AB\_Builder AB\_Stop AB\_Hyperspace AB\_Parade AB\_FormHyperspaceGate AB\_HyperspaceViaGate AB\_SensorPing AB\_SpecialAttack AB\_Retire AB\_DefenseField AB\_DefenseFieldShield AB\_HyperspaceInhibitor AB\_Salvage AB\_Steering AB\_Targeting AB\_Sensors AB\_Lights AB\_Scuttle AB\_UseSpecialWeaponsInNormalAttack

  
**Related Pages:**  

[Function Reference](FunctionReference)

[SobGroup\_AbilityActivate](FunctionSobGroup_AbilityActivate)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
