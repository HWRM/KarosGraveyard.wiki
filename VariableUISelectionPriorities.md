Homeworld 2 : [VariableUISelectionPriorities](VariableUISelectionPriorities.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Description**  

*"Definitions for context-sensitive selection priority modifiers. These modifiers are multiplied by the selection priorities defined in ShipTuning and other tuning spreadsheets. Modifiers can be applied based on sobtype, "owner" (friendly, allied, enemy) (ships only) or by ability (ships only). By default all modifiers are 1.0."* - from "data\\ui\\selectionpriorities.lua" in the RDN Tools.

  

-----

  
ModeOrder table of unknown variables. *"This table specifies the order in which command modes will override each other in the case of a tie. Ordered lowest to highest priority."*  
  
MouseOverPriorities table. *"Selection priority modifiers are defined per-command mode (see 'MainUIDefines.h'). The command mode is determined by what's under the mouse before selection is performed."*  

\[  

mode unkown variable. *"As defined in 'MainUIDefines.h'."*  
byType table. *"Table of pairs of SobTypes (see 'sobtypes.h') and modifiers."*  

\[1\] unkown variable  
\[2\] integer  

byOwner table. *"Table of pairs of SobOwners (see 'Selector.h') and modifiers."*  

SOS\_Friendly float  
SOS\_Enemy float  

byAbility table. *"Table of pairs of target abilities (see 'abilities.h') and modifiers."*  

AB\_Attack float  

\]

  
BandBoxPriorities table. *"Similar selection priorities, but specific to band-boxing instead of mouse over."*  

\[  

mode unkown variable. *"As defined in 'MainUIDefines.h'."*  
byType table. *"Table of pairs of SobTypes (see 'sobtypes.h') and modifiers."*  

\[1\] unkown variable  
\[2\] integer  

byOwner table. *"Table of pairs of SobOwners (see 'Selector.h') and modifiers."*  

SOS\_Friendly float  
SOS\_Enemy float  

byAbility table. *"Table of pairs of target abilities (see 'abilities.h') and modifiers."*  

AB\_Attack float  

\]

  
MouseOverMix table. *"The above modifiers affect the priority defined int ShipTuning et al. The following constants are used according to the following function: `P = Psob * modifiers + dist2D * dist2DModifier + (depthLogMax - log(depth)) * depthModifier`."*  

dist2DModifier float. *"Multiplied by 2D mouse-object(centre) distance."*  
depthModifier float. *"Multiplied by `(dethLogMax - log(depth))`."*  
depthLogMax float. *"`log(max distance)`"*

  
BandBoxMix table  

depthModifier float. *"Multiplied by `(dethLogMax - log(depth))`."*  
depthLogMax float. *"`log(max distance)`"*  
priorityMin float. *"Minimum priority (factor of max) considered to pass band-box filtering."*

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableUISelectionPriorities?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableUISelectionPriorities/history "Click to view recent edits to this page") :: [2006-04-23 23:06:12](http://wiki.hw2.info/VariableUISelectionPriorities/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableUISelectionPriorities/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0951 seconds
