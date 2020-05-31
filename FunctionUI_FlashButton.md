**Homeworld Remastered Karos Graveyard** : [FunctionUI\_FlashButton](FunctionUI_FlashButton)

**UI\_FlashButton(\<sScreenName\>, \<sButtonName\>, \<iNumberOfTimes\>)**  
  
**Description**  

Cause the button \<sButtonName\> on screen \<sScreenName\> to flash \<iNumberOfTimes\> times.  
Stop the button from flashing using [UI\_StopFlashButton()](FunctionUI_StopFlashButton).

  
**Example**  

`UI_FlashButton("NewTaskbar", "btnBuild", 10)`

  
**Arguments**  

**\<sScreenName\>:** the name of the screen.  
**\<sButtonName\>:** the name of the button.  
**\<iNumberOfTimes\>:** the number of times to flash the button. Using -1 causes the button to flash repeatedly until clicked.

  
**Related Pages:**  

[UI\_StopFlashButton()](FunctionUI_StopFlashButton)

[Function Reference](FunctionReference)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
