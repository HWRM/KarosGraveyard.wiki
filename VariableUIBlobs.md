Homeworld 2 : [VariableUIBlobs](VariableUIBlobs.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

From "data\\ui\\sensorsmanager\\blobs.lua".  
  

-----

  
FriendlyColour table containing RGBA components  
AlliedColour table containing RGBA components  
EnemyColour table containing RGBA components  
ResourceTOColour table containing RGBA components  
Procedural table containing RGBA components  
  
HUGE = 1  
LOD0 = AREA(120, 200)  
LOD1 = AREA(64, 128)  
LOD2 = AREA(32, 64)  
LOD3 = AREA(16, 32)  
TINY = AREA(1, 1)  
  
AVF\_NotVisible = 2048  
AVF\_Visible = 4096  
  
BPI\_BlobColour = 0  
BPI\_FootColour = 1  
BPI\_FootScale = 2  
BPI\_EquatorColour = 3  
BPI\_EquatorPosition = 4  
BPI\_EquatorScale = 5  
BPI\_RUCount = 7  
BPI\_BlobName = 8  
BPI\_BlobNameColour = 9  
BPI\_NumberParams = 10  
  
NoPriority = 0  
LowPriority = 10  
MediumPriority = 50  
HighPriority = 75  
sbFarthestBlob = 1.5  
sbNearestBlob = 0.0000001  
  
\<AllianceType\> table: friendlies|allies|enemies|resources|unknownEnemy  

colourNear table containing RGBA components  
colourFar table containing RGBA components  
colourMouseOverNear table containing RGBA components  
colourMouseOverFar table containing RGBA components  
colourFootNear table containing RGBA components  
colourFootFar table containing RGBA components  
colourMouseOverFootNear table containing RGBA components  
colourMouseOverFootFar table containing RGBA components  
colourEquatorNear table containing RGBA components  
colourEquatorFar table containing RGBA components  
equatorScale float  
protrude float  
borderPadding integer  
metaSelPriority integer  
blobColourCurve float  
blobInsideRadius float  
clickable boolian  
metaSelPriority integer  
\<BlobClass\> table  

colourParam integer  
scaleParam integer  
\<BlobType\> table: mesh  

lineWeight integer  
texture string path to "\*.tga" file  
LODs table of paiinteger/string path pairs  

placement3D table  

position table containing XYZ coordinates  
scale table containing 3D vector  
placementFlags table containing strings  
visibility table containing numbers of some type  
invisibility table containing strings beginning with "BVF\_"  
invisibility1 table containing strings beginning with "BVF\_"

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableUIBlobs?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableUIBlobs/history "Click to view recent edits to this page") :: [2006-04-23 22:59:26](http://wiki.hw2.info/VariableUIBlobs/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableUIBlobs/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1201 seconds
