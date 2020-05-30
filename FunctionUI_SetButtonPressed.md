Homeworld 2 : [FunctionUI\_SetButtonPressed](FunctionUI_SetButtonPressed.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**UI\_SetButtonPressed(\<sScreenName\>, \<sButtonName\>, \<bPressedState\>)**  
  
**Description**  

Plays the "button pressed" animation for the named button on the named screen.  
Note: the effect is purely graphical - no aspects of gameplay are affected by its use.

  
**Example**  

`UI_SetButtonPressed("NewTaskbar", "btnResource", 1)`  
Note: displays the highlighted "harvest" button, as if the player pressed and held it.

  

`UI_SetButtonPressed("NewTaskbar", "btnResource", 0)`  
Note: returns the button to its original state.

  
**Arguments**  

**\<sScreenName\>:** the name of the screen. A list of valid screens can be found in "UISettings.lua".  
**\<sButtonName\>:** the name of the button. A list of valid buttons can be found in the screen specified by \<sScreenName\>.  
**\<bPressedState\>:** boolean (1 = pressed, 0 = unpressed).

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

There is one comment on this page. \[[Display comment](http://wiki.hw2.info/FunctionUI_SetButtonPressed?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionUI_SetButtonPressed/history "Click to view recent edits to this page") :: [2005-08-09 15:40:06](http://wiki.hw2.info/FunctionUI_SetButtonPressed/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionUI_SetButtonPressed/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0759 seconds
