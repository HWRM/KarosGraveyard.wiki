**Homeworld Remastered Karos Graveyard** : [FunctionRule\_AddInterval](FunctionRule_AddInterval)

**Rule\_AddInterval(\<sRuleName\>, \<iFrameInterval\>)**  
  
**Description**  

Call the function \<sRuleName\> every \<iFrameInterval\> seconds.  
Note: the docs say once every 10 \* \<iFrameInterval\> game frames (variable between \~.1 and .3 seconds) -- which is wrong.

  
**Example**  
`  `

function updateTimer()  

...code...  

end

  

Rule\_AddInterval("updateTimer", 1)

  
  
**Related Pages:**  

[Rule\_Add](FunctionRule_Add)

[Function Reference](FunctionReference)

# Comments

# Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
