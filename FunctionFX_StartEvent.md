**Homeworld Remastered Karos Graveyard** : [FunctionFX\_StartEvent](FunctionFX_StartEvent)

**FX\_StartEvent(\<sSobGroupName\>, \<sEventName\>)**  
  
**Description**  

This command is used to trigger animation/FX events stored in ship ".event" files. The effect can be stopped with [FX\_StopEvent](FunctionFX_StopEvent)

  
**Example**  

If you want to trigger the Balcora Gate hyperspace effect seen on level 13 of the HW2 campaign, then the following is all that is required.  
`FX_StartEvent( "Gate", "Hyperspace" )`  
Where Gate is the name of a SOB containing a Balcora Gate model.

  
**Arguments**  

**\<sSobGroupName\>**: the name of the sobgroup containing the ships whose events you want to trigger.  
**\<sEventName\>**: the name of the event you wish to start.

  
**Related Pages:**  

[Function Reference](FunctionReference)

[Effect Functions](ScopeEffect)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
