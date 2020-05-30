Homeworld 2 : [MappingTutorialPebbles](MappingTutorialPebbles.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Go back to [MappingTutorial](MappingTutorial.html)**  
  
**9. Adding Pebbles & Clouds**  
  

While it is true that the following objects may also be placed within the **[DetermChunk](http://wiki.hw2.info/DetermChunk/edit "Create this page")** portion of a level file, they were not intended for this purpose. If they are not created in the **[NonDetermChunk](http://wiki.hw2.info/NonDetermChunk/edit "Create this page")** portion of the level file, then they will be igored when saving the game (between missions, for instance).

  

Pebbles:\*\*\_\_ the little brown specks which show up in sensors manager but do nothing

  

`addPebble("PebbleType", {X, Z, Y,}, ?, ?, ?)`

  

*Default values: `addPebble("Pebble_0", {0.0, 0.0, 0.0,}, 0, 0, 0)`*  
  

[PebbleType](http://wiki.hw2.info/PebbleType/edit "Create this page") **can be any of the following:**

`Pebble_0 Pebble_1 Pebble_2 Pebble_3`  
Note: using Pebble\_3 crashes the game.

  
  

Clouds:\*\*\_\_ these do no type of damage whatsoever

  

**`addCloud("?", "CloudType", {X, Z, Y,}, {R, G, B, A,}, ?, Size)`**

  

*Default values: `addCloud("polySurface1", "Cloud_NoRes", {0.0, 0.0, 0.0,}, {1, 1, 1, 1,}, 0.0, 0.0)`*  
  

**[CloudType](http://wiki.hw2.info/CloudType/edit "Create this page")** can be any of the following:

`Cloud_0 Cloud_NoRes Cloud_NoRes2 Cloud_NoRes3`  

**R**, **G**, **B** is the RGB code (0 to 255).  
Note: *"Colors are compounded when items overlap in the same locations. This intensifies the color effect. If you put two nebula's in the same location with different colors, the resulting color is a combination of the two with double the strength."* -iron\_man123  
Note: *"Clouds, dust clouds, and nebulae are only colored on the side that is lit by the local lighsources. Seen from the other side, they will appear to be black."* -bobthedog  

**A** is the alpha transparency (0 to 1).

**Size** is the dust cloud's diameter.

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/MappingTutorialPebbles?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/MappingTutorialPebbles/history "Click to view recent edits to this page") :: [2006-02-03 21:12:12](http://wiki.hw2.info/MappingTutorialPebbles/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/MappingTutorialPebbles/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0863 seconds
