**Homeworld Remastered Karos Graveyard** : [VariableUIPiePlate](VariableUIPiePlate)

pieTwkPiePieces integer. number of pieplate segments  
pieTwkHorizonPieces integer  
pieTwkPieClosestDistance float. the distance from ship drop-down to moveto point that will be considered close  
pieTwkMaxMovementDist float. maximum movement distance  
pieTwkHorizontalHashMarkLength float. horizon disc tick marks  
pieTwkVerticalHashMarkLength float. horizon disc tick marks  
pieTwkHeightSnap float. ignore for now  
pieTwkShipCloseToPlaneDistance float. if a ship less than this many units distance above the pieplate a drop-down won't be drawn  
pieTwkPieCircleSizeMax float. maximum screen percentage size of the moveto disc  
pieTwkPieCircleSizeMin float. minimum screen percentage size of the moveto disc  
pieTwkHeightFactor float. affects how fast the moveTo point goes up and down  
pieTwkBoxAngleFactor float. affects how fast the box depth can be changed  
pieTwkBlobThreshold float. distance to which resource blobs get individual feet  
  
pieTwkScaleUpTime float. how many seconds it takes for the pieplate to scale up  
pieTwkScaleDownTime float. how many seconds it takes for the pieplate to scale down  
pieTwkSeperateDiscs boolian. if this is false the transparent ring and the wireframe ring will be connected  
pieLocaleID string or localization ID. the localized ru text of hyperspace cost  
  
pieTwkMoveToDiscColour a table containing RGBA components. colour of the moveto point  
pieTwkMoveToPlanarDiscColour a table containing RGBA components. colour of the planar moveto point (when in height mode)  
pieTwkInvalidDestinationColour a table containing RGBA components. colour used when the pieplate is over an invalid destination  
pieTwkShipOnPlaneColour a table containing RGBA components. colour of a ship's drop down on the pieplate  
pieTwkClosestShipOnPlaneColour a table containing RGBA components. colour of a ship's drop down on the pieplate when the moveto point is near it  
  
Default table. default values for all command types  

innerPieColour a table containing RGBA components. colour of the inner pieplate disc  
rangePieColour a table containing RGBA components. colour of the alpha pieplate disc  
outerPieColour a table containing RGBA components. colour of the outer pieplate disc

  
\<[CommandName](CommandName)\> table. command specific values. See [Command Names](VariableCommandNames).  

innerPieColour a table containing RGBA components. colour of the inner pieplate disc  
rangePieColour a table containing RGBA components. colour of the alpha pieplate disc  
outerPieColour a table containing RGBA components. colour of the outer pieplate disc

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
