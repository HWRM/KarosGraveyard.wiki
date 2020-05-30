Homeworld 2 : [FunctionaddSquadron](FunctionaddSquadron.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**addSquadron(\<sSquadronName\>, \<sSquadronType\>, \<tPosition\>, \<iPlayerIndex\>, \<tRotation\>, \<iNumberShips\>, \<bHyperspace\>)**  
  
**Description**  

Adds a ship or squadron to a player's fleet. Only used in ".level" files.

  
**Example**  

`addSquadron("Mommy", "Hgn_Mothership", {1614, 141, 5229,}, 0, {0, 0, 0,}, 0, 1)`

  
**Arguments**  

**\<sSquadronName\>**: the name of the squadron being added. Note: Can be anything you want. It is for future use with [addToSOBGroup](FunctionaddToSOBGroup.html).  
**\<sSquadronType\>**: the type of the squadron being added.  
**\<tPosition\>**: a table containing the X, Y, and Z coordinates (in that order).  
**\<iPlayerIndex\>**: the index number of the squadron's owner.  
**\<tRotation\>**: a table containing the X, Y, and Z rotation angles (in that order; in degrees).  
**\<iNumberShips\>**: the number of ships spawned in the squadron. No effect on single ships.  
**\<bHyperspace\>**: determines if the squadron exists in hyperspace. 1 = in hyperspace, 0 = in real space.

  
**Scope**  

  - [Level](ScopeLevel.html)

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Malignus's Mapping Tutorial](MappingTutorial.html)

There are 2 comments on this page. \[[Display comments](http://wiki.hw2.info/FunctionaddSquadron?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/FunctionaddSquadron/history "Click to view recent edits to this page") :: [2007-01-10 01:52:39](http://wiki.hw2.info/FunctionaddSquadron/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionaddSquadron/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0695 seconds
