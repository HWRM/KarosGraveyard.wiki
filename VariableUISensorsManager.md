**Homeworld Remastered Karos Graveyard** : [VariableUISensorsManager](VariableUISensorsManager)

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

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
