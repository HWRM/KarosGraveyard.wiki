Homeworld 2 : [FunctionSobGroup\_IsGateDeployed](FunctionSobGroup_IsGateDeployed.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**SobGroup\_IsGateDeployed(\<sGate1Name\>, \<sGate2Name\>)**  
  
**Description**  

Returns true if the gates \<sGate1Name\> and \<sGate2Name\> are deployed and linked.  
Note: use [SobGroup\_FormHyperspaceGate](FunctionSobGroup_FormHyperspaceGate.html) to deploy the gates.

  
**Example**  

`if (SobGroup_IsGateDeployed("WaveOne_Gate_a", "WaveOne_Gate_b") == 1) then ...code... end`

  
**Arguments**  

**\<sGate1Name\>, \<sGate2Name\>**: the names of the sobGroups containing the gates to check.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[SobGroup\_FormHyperspaceGate](FunctionSobGroup_FormHyperspaceGate.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionSobGroup_IsGateDeployed?show_comments=0)\]

Modified as the arguments were somewhat incorrectly stated

\-- [SunTzu](SunTzu.html) (2005-12-26 05:14:10)

Does it make a difference if the gates are linked to each other?

\-- 0-3pool107-112.nas29.houston4.tx.us.da.qwest.net (2006-01-09 23:34:36)

I realise 'gate' and 'deployed' were misleading. It should be clear now. I hope :D

\-- [SunTzu](SunTzu.html) (2006-01-10 14:33:21)

[Page History](http://wiki.hw2.info/FunctionSobGroup_IsGateDeployed/history "Click to view recent edits to this page") :: [2006-01-15 07:18:57](http://wiki.hw2.info/FunctionSobGroup_IsGateDeployed/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionSobGroup_IsGateDeployed/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0981 seconds
