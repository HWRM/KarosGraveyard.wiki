Homeworld 2 : [TutorialNewIonTurretSS](TutorialNewIonTurretSS.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Create a New Weapon Subsystem (kinetic, ion, etc)** by [Multiplicity](MultiPlicity.html). Edited by Mikail.  
  
dir = directory  
folder = dir  
  
This process is mostly the same as the missile tutorial, with the following exceptions **(which you must read):**  
  
1\) Instead of dealing with the "\\missile" dir and modifying/creating the ".miss" files/dirs (as you would in the missile tutorial), you will be dealing with the "\\subsystem" dir and modifying/creating the corresponding ".subs" files/dirs.  
  
2\) It is not necessary to copy over anything from the "\\weaponsfire" directory unless you intend to modify the ".wf" (weaponsfire) file (in which case you may or may not wish to create a new one).  
Note: true for ion beams. Dont know about others. So, if HW2 crashes, try copying it over.  
  
3\) You must edit the corresponding ".subs" file(s), and change the last line (the **weapon's name**) to the new weapon name.  
The weapon name is the **2nd** parameter (the **1st** parameter being `NewSubSystemType`).  
  
4\) Now you should read [How to Create a New Missile Type](TutorialNewMissileType.html).  
  
**Related Pages:**  

[Tutorials](Tutorials.html)

[How to Create a New Missile Type](TutorialNewMissileType.html)

There is one comment on this page. \[[Display comment](http://wiki.hw2.info/TutorialNewIonTurretSS?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialNewIonTurretSS/history "Click to view recent edits to this page") :: [2005-07-08 01:19:12](http://wiki.hw2.info/TutorialNewIonTurretSS/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialNewIonTurretSS/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MultiPlicity](MultiPlicity.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0923 seconds
