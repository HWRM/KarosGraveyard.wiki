Homeworld 2 : [VariableUIPings](VariableUIPings.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

From "data\\ui\\pings\\pings.lua".  
  

-----

  
HUGE = 1  
LOD0 = AREA(120, 200)  
LOD1 = AREA(64, 128)  
LOD2 = AREA(32, 64)  
LOD3 = AREA(16, 32)  
TINY = AREA(1, 1)  
INFINITE = 100000000000000000000.0  
  
PPI\_PingSize = 0  
PPI\_Label = 1  
PPI\_FootScale = 2  
PPI\_FootColour = 3  
PPI\_Description0 = 4  
PPI\_Description1 = 5  
PPI\_Description2 = 6  
PPI\_Description3 = 7  
PPN\_NumberParams = 8  
  
[NoPriority](http://wiki.hw2.info/NoPriority/edit "Create this page") = 0  
[LowPriority](http://wiki.hw2.info/LowPriority/edit "Create this page") = 10  
[MediumPriority](http://wiki.hw2.info/MediumPriority/edit "Create this page") = 50  
[HighPriority](http://wiki.hw2.info/HighPriority/edit "Create this page") = 75  
  
[PingManagerUpdateRate](http://wiki.hw2.info/PingManagerUpdateRate/edit "Create this page") float  
  
templates table  

\<[PingName](http://wiki.hw2.info/PingName/edit "Create this page")\> table  

minGrowSize float  
maxGrowSize float  
minWorldSize float  
growTime float  
pauseTime float  
lifespan float  
metaSelPriority float  
metaSelPrioritySM float  
battleStatusGood float  
battleStatusBad float  
minWidth float  
minHeight float  
pingSfxPatch string path  
emitterSfxPatch string path  
battleGoodPatch string path  
battleBadPatch string path  
footColour a table containing RGBA components  
mouseOverFootColour a table containing RGBA components  
\<[ElementClass](http://wiki.hw2.info/ElementClass/edit "Create this page")\> table  

scaleParam float  
\<[ElementType](http://wiki.hw2.info/ElementType/edit "Create this page")\> table: mesh|texture|text  

colour a table containing RGBA components  
lineWeight float  
dropshadow boolian  
renderFlags a table containing two strings  
LODs table containing integer/string pairs  

placement2D table  

factorX float  
factorY float  
plusX float  
plusY float  
factorWidth float  
factorHeight float  
minWidth float  
minHeight float  
maxWidth float  
maxHeight float  
minATIArea float  
maxATIArea float  
visibility table containing strings beginning with "PVF\_"  
invisibility table containing strings beginning with "PVF\_"  
placementFlags table containing two strings

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableUIPings?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableUIPings/history "Click to view recent edits to this page") :: [2006-01-19 14:46:41](http://wiki.hw2.info/VariableUIPings/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableUIPings/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0729 seconds
