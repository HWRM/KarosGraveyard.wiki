Homeworld 2 : [FunctionATI\_LoadTemplates](FunctionATI_LoadTemplates.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**ATI\_LoadTemplates(\<sFileName\>)**  
  
**Description**  

Load one or more ATI templates from a particular script.  
Contents of table **SCAR\_ATITemplates** will be loaded as ATI templates.  
Contents of table **SCAR\_UIGraphic2D** will be loaded as **UIGraphic2Ds**.  
Contents of table **SCAR\_UIGraphic3D** will be loaded as **UIGraphic3Ds**.  
Also loads **UIGraphics** if specified.

  
**Example**  

`ATI_LoadTemplates("data:LevelData\\Multiplayer\\ResourceRace\\ATI.lua")`

  
**Arguments**  

**\<sFileName\>**: the name and path of the file to load templates from.

  
**Related Pages:**  

[Function Reference](FunctionReference.html)

[Gametype Scope](ScopeGameType.html)

[SCAR (SCripting at Relic) Reference](ArchiveSCARRef.html)

[Basic tutorial for ATI text templates](TutorialATITextTemplate.html)

 Comments \[[Hide comments/form](http://wiki.hw2.info/FunctionATI_LoadTemplates?show_comments=0)\]

I can't understand the description.

\-- [MiKail](MiKail.html) (2006-04-25 14:40:33)

It is Relic's :D The function just loads tables from a script that are used to format text/graphics displayed with ATI\_ functions. There is an example of those tables in the resource race gametype in RDN documents.

\-- [SunTzu](SunTzu.html) (2006-04-26 13:21:35)

er... huh?

\-- [MiKail](MiKail.html) (2006-05-06 08:49:03)

lol I can't see where is the problem. Did you look at the resource race files from the RDN package?

\-- [SunTzu](SunTzu.html) (2006-05-09 14:58:39)

I think we need a working example that isn't tied to the resource race mod, I vote for a simple thing like a variable being displayed to an ATI rectangle in minimal code, cause I certianly haven't gotten it to work...

\-- [EvilleJedi](EvilleJedi.html) (2006-05-31 19:58:20)

Example given in a tutorial page (last link in related pages)

\-- [SunTzu](SunTzu.html) (2006-06-01 08:31:34)

[Page History](http://wiki.hw2.info/FunctionATI_LoadTemplates/history "Click to view recent edits to this page") :: [2006-06-01 08:30:58](http://wiki.hw2.info/FunctionATI_LoadTemplates/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/FunctionATI_LoadTemplates/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1241 seconds
