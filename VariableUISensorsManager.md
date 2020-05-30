Homeworld 2 : [VariableUISensorsManager](VariableUISensorsManager.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

From "data\\ui\\sensorsmanager\\sensorsmanager.lua".  
  

-----

  
smTwkBlinkTime float  
smTwkZoomTime float  
smTwkZoomMainView float  
smTwkZoomOutDistance float  
smTwkMinZoomOutDistance float  
smTwkMaxZoomOutDistance float  
smTwkNearClipPlane float  
smTwkFarClipPlane float  
smTwkFocusCull float  
smTwkMaxMovementDistance float  
smTwkWidescreen boolian  
smTwkBlinkTransitionTime float  
smTwkBlinkOnFraction float (0 to 1)  
smTwkHighlightMaxAlpha float (0 to 1)  
  
friendlyPixelColour table containing RGBA components  
alliedPixelColour table containing RGBA components  
enemyPixelColour table containing RGBA components  
neutralPixelColour table containing RGBA components  
friendlyPixelSize integer  
alliedPixelSize integer  
enemyPixelSize integer  
missilePixelSize integer  
missilePixelColour table containing RGBA components  
miscPixelSize integer  
miscPixelColour table containing RGBA components  
worldPlaneColour table containing RGBA components  
worldLineColour table containing RGBA components  
worldPlaneToWorldBoundSize boolian  
horizonToCameraZoom float  
letterboxAspect float  
smWorldplaneFlashOnTime float  
smWorldplaneFlashOffTime float  
  
SPI\_WorldPlaneScale = 1  
SPI\_HorizonLineScale = 2  
SPI\_HorizonOrigin = 3  
SPI\_WorldPlaneColour = 4  
SPI\_WorldLineColour = 5  
  
horizonRadius float  
horizonHeight float  
horizonNumberScale float  
horizonNumberAspect float  
  
worldGraphics table  

\[  

scaleParam integer  
colourParam integer  
\<ObjectClass\> table: mesh|texture|text  

colour table containing RGBA components  
lineWeight integer  
texture table containing string path to "\*.tga" file  
LODs table containing integer/string path pairs  

placement3D table  

placementFlags table containing strings  
position table containing XYZ coordinates  
scale table containing 3D vector  
visibility table containing 0 (zero) or strings beginning with "SVF\_"  
invisibility table containing 0 (zero) or strings beginning with "SVF\_"  

\]

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableUISensorsManager?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableUISensorsManager/history "Click to view recent edits to this page") :: [2006-04-23 22:59:58](http://wiki.hw2.info/VariableUISensorsManager/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableUISensorsManager/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0862 seconds
