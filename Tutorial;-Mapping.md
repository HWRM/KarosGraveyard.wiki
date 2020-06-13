**Malignus's 'How to Make Maps for Homeworld 2'**  
  
Make sure you do this in order; the map files are mostly divided into **DetermChunk()** and **NonDetermChunk()** portions, and it matters what goes where.  
Tip: if you'd like to practice by editing other people's maps, but you haven't purposely downloaded any, you might find some in your "Bin\Profiles\levels\" directory. If you've played some custom levels online that were hosted by other players, then this is where Homeworld 2 will have stored them. -Mikali  
Note: this tutorial deals primarily with making maps for multiplayer and CPU matches -- not singleplayer campaigns.  
  
**Starting Your Map**  

1\. [Creating the Map Directory](Tutorial;-MappingLevelInfo)  
2\. [Creating a ".level" File](Tutorial;-MappingLevelInfo)  
3\. [In-game Level Info](Tutorial;-MappingLevelInfo)  
4\. [Player Info](Tutorial;-MappingLevelInfo)

  
**DetermChunk() Portion** Everything described in this section must be contained within the **DetermChunk** function.  

5\. [Adding Player Start Positions](Tutorial;-MappingStartPositions)  
6\. [Setting the Map Size](Tutorial;-MappingStartPositions)  
7\. [Adding Ships & Megaliths](Tutorial;-MappingShips)  
8\. [Adding Resources & Dust Clouds](Tutorial;-MappingResources)

  
**NonDetermChunk() Portion** Everything described in this section must contained within the **NonDetermChunk** function.  

9\. [Adding Clouds & Pebbles](Tutorial;-MappingPebbles)  
10\. [Map Info](Tutorial;-MappingMapExtra)  
11\. [Adding Fog](Tutorial;-MappingMapExtra)  
12\. [Level Thumbnails](Tutorial;-MappingMapExtra)  
13\. [Compiling Maps](Tutorial;-MappingMapExtra)

  
#### Related Pages

[Tutorials](Tutorial-Reference)

[Discussion](http://web.archive.org/web/http://forums.relicnews.com/archive/index.php?t-19221.html)

[Download in MS Word format](http://web.archive.org/*/www.craiggie.net/How%20to%20Map%20for%20Homeworld%202.doc)

[Download in PDF format](http://web.archive.org/*/www.craiggie.net/How%20to%20Map%20for%20Homeworld%202.pdf)

## Comments

The blue note above regarding [DetermChunk](DetermChunk)() and end could be elaborated upon. Maybe given its own subsection.

--Mikali (2003-11-18 15:23:51)

Placed clouds and pebbles into their own, new section.

--Mikali (2006-02-03 12:46:46)

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
