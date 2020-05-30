Homeworld 2 : [TutorialTraverseTables](TutorialTraverseTables.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Retrieve Values from Within Different Files** by Mikail  
  
**Retrieving Values**  
  

Let's say, for example, you have a file called "[MyCustomVariables](http://wiki.hw2.info/MyCustomVariables/edit "Create this page").lua", and in it you've placed a variable called **[MySpecialVariable](http://wiki.hw2.info/MySpecialVariable/edit "Create this page")**. Let's also say that you have another file called "[MyGameRule](http://wiki.hw2.info/MyGameRule/edit "Create this page").lua", and in that file you need to know the value of the variable, **[MySpecialVariable](http://wiki.hw2.info/MySpecialVariable/edit "Create this page")**. Well, you could retrieve the value of that variable by using the **dofilepath()** function. E.g., if the code below were inserted into "[MyGameRule](http://wiki.hw2.info/MyGameRule/edit "Create this page").lua", it would read the contents of "[MyCustomVariables](http://wiki.hw2.info/MyCustomVariables/edit "Create this page").lua" and print the value of **[MySpecialVariable](http://wiki.hw2.info/MySpecialVariable/edit "Create this page")**.

  

    dofilepath("data:MyCustomVariables.lua")
    print(MySpecialVariable)

  
  
  
**Retrieving Values from Within Tables**  
  

In this example we're going to try and retrieve and print the value of the variable, **ThingToBuild**, for every ship of every race in the **build** table in "build.lua". We do this by first retrieving the list of races from the **races** table within "race.lua". Then we traverse the **build** table in each race's "build.lua" in order to retrieve the value for **ThingToBuild**.  
In the example below, the contents of each race's **build** table will not interfere with each other from one iteration of the loop to the next, since all processing of the tables is done within the scope of one iteration.  
You can insert the following code into the **OnInit()** function of "deathmatch.lua", and then check the text output in "HW2.log" to see if it works.

  

    -- get the list of races from "race.lua".
    dofilepath([[data:scripts/race.lua]])
    
    -- for every race (for every entry in the "races" table)...
    for k, iCount1 in races do
    
        -- get the name of the race (the very first entry in the table "k") and append it to the file path
        -- in order to get that race's "build.lua".
        dofilepath([[data:scripts/building and research/]] .. races[k][1] .. [[/build.lua]])
    
        -- if a "build.lua" for this race exists (if "build.lua" has a table named "build" in it)...
        if build then
    
            -- for every entry within the "build" table...
            for j, iCount2 in build do
    
                -- if the entry "j" exists...
                if build[j] then
                    -- print the value for "ThingToBuild".
                    print(build[j].ThingToBuild)
                end
            end
        end
    end

  
  

You could then compare the returned values against, for instance, the makeup of a player's fleet.

  
**Discussion:**  

  - [Tutorial: Retrieving Values from within Different Files](http://forums.relicnews.com/showthread.php?s=&threadid=24344)![http://forums.relicnews.com/showthread.php?s=\&threadid=24344](http://wiki.hw2.info/images/url.png)

  
**Related Pages:**  

[Tutorials](Tutorials.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/TutorialTraverseTables?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialTraverseTables/history "Click to view recent edits to this page") :: [2005-09-06 20:26:25](http://wiki.hw2.info/TutorialTraverseTables/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialTraverseTables/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0923 seconds
