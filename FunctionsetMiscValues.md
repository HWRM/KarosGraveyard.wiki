Homeworld 2 : [FunctionsetMiscValues](FunctionsetMiscValues.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**setMiscValues(, , )**  
  
**Description**  

Determines barrel recoil and slave firing delay for the associated weapon (this function is found in the \*.wepn file.)

  
**Example**  

`setMiscValues(NewWeaponType, 1, 2)`

  
**Arguments**  

1.  **\<vObjectType\>**: should always be `NewWeaponType`.
2.  **\<fRecoilDistance\>**: how far (in meters) the barrel recoils after firing.
3.  **\<fSlaveFireDelay\>**: delay (in seconds) between the weapon firing and the slave firing. Note: The total time it takes to fire the weapon and all of its slaves must be less than the weapon's firing time (see [StartWeaponConfig](FunctionStartWeaponConfig.html).)

  
**Related Pages:**  

[StartWeaponConfig](FunctionStartWeaponConfig.html)

[Object Scope](ScopeObject.html)

[Function Reference](FunctionReference.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionsetMiscValues?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionsetMiscValues/history "Click to view recent edits to this page") :: [2006-01-20 14:15:23](http://wiki.hw2.info/FunctionsetMiscValues/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionsetMiscValues/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ZaTcH](ZaTcH.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0819 seconds
