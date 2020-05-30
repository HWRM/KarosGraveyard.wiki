Homeworld 2 : [FunctionAddSubSystemAbility](FunctionAddSubSystemAbility.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**AddSubSystemAbility(\<rSubSystem\>, \<sAbility\>, \<?\>, \<sTarget\>, \<fRadius\>)**  
  
**Description**:  

This function is called within a .subs file. It grants the ability specified with \<sAbility\> to the ships defined with \<sTarget\>.

  
**Example**:  

`AddSubSystemAbility(NewSubSystemType, "Cloak", 1, "ThisShipOnly", 0)`

  
**Arguments**:  

**\<rSubSystem\>**: Reference to the subsystem. This should be NewSubSystemType.  
**\<sAbility\>**: Specifies the ability that is granted. "Cloak", "Hyperspace" and "HyperspaceInhibitor" are available. "DefenseField" might be available as well. Note that the names of the abilities are **not** the same as in [addAbility](FunctionaddAbility.html).  
**\<?\>**: Possibly an active/inactive boolean flag.  
**\<sTarget\>**: Specifies which ships within the fRadius receive the specified ability. Possible values are "OwnShipsWithinRadius" and "ThisShipOnly", both used within the stock HW2 subsystems. Other definitions might be available.  
**\<fRadius\>**: The radius within which any ship allowed by the \<sTarget\> setting is granted the specified ability.

  
**Scope**  

  - [Level](ScopeLevel.html)

  
**Related Pages:**  

[addShipAbility](FunctionAddShipAbility.html)

[addAbility](FunctionaddAbility.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/FunctionAddSubSystemAbility?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionAddSubSystemAbility/history "Click to view recent edits to this page") :: [2006-08-28 05:23:39](http://wiki.hw2.info/FunctionAddSubSystemAbility/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionAddSubSystemAbility/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [SunTzu](SunTzu.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0847 seconds
