Homeworld 2 : [MappingBasicShapes](MappingBasicShapes.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Make Resource Patches in Simple Shapes** by [Mikail](MiKail.html)  
  
I've created some functions that allow you to create simply shaped RU patches. I've made the variables to be similar to those used by HW1. So, if you have experience making maps for HW1, this will be a lot easier for you.  
  
In the functions below, replace the **\#**'s with the desired numerical values. **ru** is the number of asteroids. **type** is the type of asteroid, e.g. **"Asteroid\_2"**. **posX**, **posZ**, and **posY** are the coordinates of the patch's center. **rotY** and **rotZ** are the angles of rotation around, firstly, the Y-axis and, secondly, the Z-axis (the object is rotated around the Y-axis first, and the Z-axis second). The other variables should be self-explanatory.  
  
**Basic Shape Functions**  
  

**Cylinders:**

  

` ru = #; type = "Text"; radiusInner = #; radiusOuter = #; height = #; posX = #; posZ = #; posY = #; rotY = #; rotZ = #;  `

for i = 0, ru, 1 do  

r = random(radiusInner, radiusOuter); v = random(0, 360); h = random(-1\*height, height);  
addAsteroid(type, {posX + cos(rotZ)\*(sin(rotY)\*h+cos(rotY)\*r\*cos(v))-sin(rotZ)\*r\*sin(v), posZ + cos(rotY)\*h-sin(rotY)\*r\*cos(v), posY + sin(rotZ)\*(sin(rotY)\*h+cos(rotY)\*r\*cos(v))+cos(rotZ)\*r\*sin(v)}, 100, 0, 0, 0, 0);  

end

  
  

**Spheres:**

  

` ru = #; type = "Text"; radiusInner = #; radiusOuter = #; posX = #; posZ = #; posY = #;  `

for i = 0, ru, 1 do  
r = random(radiusInner, radiusOuter); � = random(0, 180); � = random(0, 360);  
addAsteroid(type, {posX + sqrt(r^2-(r\*cos(�))^2)\*cos(�), posZ + r\*cos(�), posY + sqrt(r^2-(r\*cos(�))^2)\*sin(�)}, 100, 0, 0, 0, 0);  

end

  
  

**Boxes:**

  

` ru = #; type = "Text"; length = #; height = #; width = #; posX = #; posZ = #; posY = #; rotY = #; rotZ = #;  `

for i = 0, ru, 1 do  

l = random(-1\*length, length); w = random(-1\*width, width); h = random(-1\*height, height);  
addAsteroid(type, {posX + cos(rotZ)\*(sin(rotY)\*h+cos(rotY)\*l)-sin(rotZ)\*w, posY + cos(rotY)\*h-sin(rotY)\*l, posZ + sin(rotZ)\*(sin(rotY)\*h+cos(rotY)\*l)+cos(rotZ)\*w}, 100, 0, 0, 0, 0);  

end

  
  
**Unified Function**  
  

I have also created a unified function that performs all of the same functions as those above.  
Read about it [here](UserFunctionasteroidAdd.html).

  
**Discussion:**  

  - [Discussion](http://forums.relicnews.com/showthread.php?s=&threadid=20865&highlight=basic+shapes)![http://forums.relicnews.com/showthread.php?s=\&threadid=20865\&highlight=basic+shapes](http://wiki.hw2.info/images/url.png)

  
**Related Pages:**  

[Tutorials](Tutorials.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/MappingBasicShapes?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/MappingBasicShapes/history "Click to view recent edits to this page") :: [2004-02-24 03:01:21](http://wiki.hw2.info/MappingBasicShapes/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/MappingBasicShapes/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0959 seconds
