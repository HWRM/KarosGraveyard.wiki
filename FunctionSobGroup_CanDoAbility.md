Homeworld 2 : [FunctionSobGroup\_CanDoAbility](FunctionSobGroup_CanDoAbility.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_CanDoAbility(\<sSobGroupName\>, \<iAbility\>)**  
  
**Description**  

Returns true if any ship in \<sSobGroupName\> can perform the specified ability.  
Note: to activate an ability us [SobGroup\_AbilityActivate](FunctionSobGroup_AbilityActivate.html).

  
**Example**  

`if (SobGroup_CanDoAbility("V_Inf_Carrier", AB_Builder) == 1) then` ...code... `end`

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup.  
**\<iAbility\>**: Valid abilities are:  

AB\_None AB\_Move AB\_Attack AB\_Guard AB\_Repair AB\_Cloak AB\_Harvest AB\_Mine AB\_Capture AB\_Dock AB\_AcceptDocking AB\_Builder AB\_Stop AB\_Hyperspace AB\_Parade AB\_FormHyperspaceGate AB\_HyperspaceViaGate AB\_SensorPing AB\_SpecialAttack AB\_Retire AB\_DefenseField AB\_DefenseFieldShield AB\_HyperspaceInhibitor AB\_Salvage AB\_Steering AB\_Targeting AB\_Sensors AB\_Lights AB\_Scuttle AB\_UseSpecialWeaponsInNormalAttack

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SobGroup\_AbilityActivate](FunctionSobGroup_AbilityActivate.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionSobGroup_CanDoAbility?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionSobGroup_CanDoAbility/history "Click to view recent edits to this page") :: [2006-01-20 13:44:22](http://wiki.hw2.info/FunctionSobGroup_CanDoAbility/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_CanDoAbility/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0804 seconds
