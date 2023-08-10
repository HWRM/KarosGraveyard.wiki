**setEngineGlow(vObjectType,1,1,1.02,20,300,50,1.5,{<fColorR, fColorG, fColorB, fColorA});**

#### Description 
- Configures capital ship style engine glow mesh. Normally called from a .ship file. 

#### Example 
```lua
setEngineGlow(NewShipType,1,1,1.02,20,300,50,1.5,{0.27, 0.47, .69, 0.25}); 
```

#### Arguments 
- **\<vObjectType>**: Usually NewShipType.
- **\<maxTranslation>**
- **\<flickerMin>**
- **\<flickerMax>**
- **\<flickerFrequency>**
- **\<blurStartDistance>**
- **\<blurFullOnDistance>**
- **\<maxBlur>**
- **\<glowColour>**

#### Scope
- [Object](Scope;-Object)
- [Ship](Scope;-Ship)

#### Related Pages
- [Function Reference](Function-Reference)

## Comments
Function params are untested and pulled from EXE disassembly.

## Page Status
Updated Formatting? Yes  
Updated for HWRM? Yes  