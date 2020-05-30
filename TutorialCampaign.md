Homeworld 2 : [TutorialCampaign](TutorialCampaign.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Create a Singleplayer Campaign** by Wyvern. [Discussion](http://forums.relicnews.com/showthread.php?s=&threadid=21997)![http://forums.relicnews.com/showthread.php?s=\&threadid=21997](http://wiki.hw2.info/images/url.png)  
  
I've had a couple of people ask me how to create a single player game. I'm still learning, myself, so everything I'm going to add here just comes from my personal experience. Feel free to correct me or add stuff that I've missed, etc. As I learn more and confirm/disprove theories about what is going on, I'll update it.  
  
I'm going to assume that you have already completed the design documentation for your mod. If you have not or don't know what that is, I recommend that you head over to [www.gamedev.net](http://www.gamedev.net/)![http://www.gamedev.net](http://wiki.hw2.info/images/url.png) and start reading some game design/storyline development articles. Most of them are pretty advanced, so they may go into more detail than is necessary for a mod. But, they give a general idea about what is needed.  
(Someone has made a simplified version of Chris Taylor's (ala Dungeon Siege, Total Annihilation) **Design Document Template**, but I can't find the URL.) I'm also going to assume that you understand how LUA scripting works... or at least are smart enough to figure it out.  
  
Because I don't feel very creative, I'm just going to expand upon the "Postmortem" Campaign in the [RDN Tools](RDNTools.html) SCAR documentation. Read this documentation before making your campaign. I'm also going to describe how to localize a campaign, though I recommend that you get a native speaker of the language you wish to translate to (Babel Fish ain't that grand - try translating English to German, and then back again - good for a laugh\!).  
  
Final note before we begin: we are going to override the single player campaign "Ascension". It is not ideal, but it's the best we've been able to do so far. I highly recommend that you create a new profile before you start testing your SP campaign.  
  
Ok, I lied. This is the Final Note: *READ THE ENTIRE DOCUMENT BEFORE YOU BEGIN - TWICE.*  
  
  
**Step One: Creating the Mission Folder Hierarchy**  
  

Go to your "[Homeworld2](Homeworld2.html)\\Data\\" directory and create the following directories:  

"LevelData\\"  
"LevelData\\Campaign\\"  
"LevelData\\Campaign\\Ascension\\"

  

For each level you want to have in the campaign, you need to create a directory, e.g.:  

"LevelData\\Campaign\\Ascension\\m01\\"  
"LevelData\\Campaign\\Ascension\\m02\\"  
...  
"LevelData\\Campaign\\Ascension\\mNN\\"

  

You can name these directories whatever you want. I recommend the "m\#\#" format or something similar. Relic used the following:  

"LevelData\\Campaign\\Ascension\\m01\_tanis\\"  
"LevelData\\Campaign\\Ascension\\m02\_hiigara\\"  
...  
"LevelData\\Campaign\\Ascension\\m15\_homeworld\\"

  

For the Postmortem campaign, we are going to make two missions so that the use of persistent fleets can be demonstrated. So, create the following directories:  

"LevelData\\Campaign\\Ascension\\m01\\"  
"LevelData\\Campaign\\Ascension\\m02\\"

  

While we are creating directories, we are also going to create the directories required for localizing the campaign. You will need to add the same directories for English, French, Spanish, German, Leet, Braille, or whatever language you decide to support.

  

In the "[Homeworld2](Homeworld2.html)\\Data\\" directory create the following directories:  

"Locale\\"  
"Locale\\\<[LanguageToSupport](LanguageToSupport.html)\>\\"  
"Locale\\\<[LanguageToSupport](LanguageToSupport.html)\>\\Campaign\\"  
"Locale\\\<[LanguageToSupport](LanguageToSupport.html)\>\\Campaign\\Ascension\\"  
"Locale\\\<[LanguageToSupport](LanguageToSupport.html)\>\\Campaign\\Ascension\\m01\\"  
"Locale\\\<[LanguageToSupport](LanguageToSupport.html)\>\\Campaign\\Ascension\\m02\\"

  
  
**Step Two: Creating the Campaign File**  
  

We now need to create the campaign file. So, in the "Leveldata\\Campaign\\" directory create a new file called:  

"Ascension.Campaign"

  

Why "Ascension.Campaign" and not "Postmortem.Campaign"? This is because we are overriding the "Ascension" campaign so that we can actually run our custom campaign.

  

Open the "Ascension.Campaign" file and enter this code in:  

` -- This is the name of our campaign.  It is displayed to the left of the mission select screen. displayName = "Postmortem"  `

\-- This creates the structure for the missions  
Mission = {}

  

\-- The first mission's details  
Mission\[1\] =  
{  

\-- This tells the game to play the animatic prior to the game starting  
\-- postload = function ()  
\-- playAnimatic("data:animatics/A00.lua",1,1);  
\-- end,

  

\-- Informs the game where to get the mission information from  
directory = "M01",

  

\-- The name of the level to load  
level = "M01.level",  

  

\-- Tells the game what to do when the mission is complete  
postlevel = function ( bWin )  

if bWin == 1 then  

postLevelComplete()  

end  

end,

  

\-- This is the title of the mission in the mission selection screen  
displayName = "Mission One",

  

\-- This is the description of the mission in the mission selection screen  
description = "The first Postmortem mission",  

}

  

Mission\[2\] =  
{  

directory = "M02",  
level = "M02.level",  
postlevel = function ()  

postLevelComplete()  

end,  
displayName = "Mission Two",  
description = "The second Postmortem mission",  

}

  

Why are the **postlevel** fields of Mission 1 and Mission 2 different? Well, Mission 1 checks to see if a certain value was set when the mission ended. If it's true it moves on to the next mission. Mission 2 moves on to the next mission regardless. At least that's my understanding of it; please correct me if I'm wrong.

  
  
**Step Three: More File Creation**  
  

For each mission that you have in the campaign file, you absolutely must have the "\*.level" and "\*.lua" files. The ".level" file has to be the same as the name given in the campaign file. The ".lua" has to have the same name as the ".level" file. It is recommended that you have a "[TeamColor](http://wiki.hw2.info/TeamColor/edit "Create this page").lua" in each mission folder. It controls the colour of each of the players in the campaign (each CPU-controlled fleet counts as a player). Seeing as we are going to localize the campaign, each mission directory also requires a "Datafiles.lua".

  

For the Postmortem campaign we need the following files.

  

In "Ascension\\m01\\" we need:  

"M01.level"  
"M01.lua"  
"Teamcolour.lua"  
"Datafiles.lua"

  

In "Ascension\\m02\\" we need:  

"M02.level"  
"M02.lua"  
"Teamcolour.lua"  
"Datafiles.lua"

  
  
**Step Four: ".level" Creation**  
  

To create a level that actually looks good, you have to have Maya, as well as the necessary skills to use it. However, you can also make a basic ".level" file using Notepad. So, seeing as this is just a test campaign, and that I have neither Maya nor the skill to use it if I did, we'll be using Notepad.

  

So, copy the following into "m01.level":  

`function DetermChunk()`

addSquadron("Hgn\_Mothership", "Hgn\_Mothership", {1614, 141, 5229}, 0, {0, 0, 0}, 0, 1)  
addSphere("Mothership\_EnterVolume", {1641, 101, 5231}, 488.991)

  

setWorldBoundsInner({0, 0, 0}, {30000, 30000, 30000})  
createSOBGroup("MotherShip")  
addToSOBGroup("Hgn\_Mothership", "MotherShip")  

end -- End of deterministic function

  

function NonDetermChunk()  

fogSetActive(0)  
setGlareIntensity(0)  
setLevelShadowColour(0, 0, 0, 1)  
loadBackground("m03")  
setSensorsManagerCameraDistances(12000, 60000)  
setDefaultMusic("Data:sound/music/STAGING/STAGING\_04")  

end -- End of nondeterm function

  
  

\-- HeaderInfo: max number of players allowed on this level  
maxPlayers = 1;

  

\-- PlayerInfo: info on each possible player in this level  
player = {};  
player\[0\] =  
{  

id = 0,  
name = , resources = 20000, raceID = 1, startPos = 1, }\#\# In "m02.level" copy this: \#\#function [DetermChunk](http://wiki.hw2.info/DetermChunk/edit "Create this page")() -- Player Startpoint. addPoint("[PlayerStartPoint](PlayerStartPoint.html)", {0, 0, 12300}, {0, 180, 0}) setWorldBoundsInner({0, 0, 0}, {30000, 30000, 30000}) end -- End of deterministic function function [NonDetermChunk](http://wiki.hw2.info/NonDetermChunk/edit "Create this page")() fogSetActive(0) setGlareIntensity(0) setLevelShadowColour(0, 0, 0, 1) loadBackground("m03") setSensorsManagerCameraDistances(12000, 60000) setDefaultMusic("Data:sound""/music/STAGING/STAGING\_04")  

end -- End of nondeterm function

  
  

\-- HeaderInfo: max number of players allowed on this level  
maxPlayers = 1;

  

\-- PlayerInfo: info on each possible player in this level  
player = {};  
player\[0\] =  
{  

id = 0,  
name = , resources = 20000, raceID = 1, startPos = 1, }\#\# In "m02.level" we just add a start point. \*\*\_\_Step Five: "TeamColour.lua"\_\_\*\* This sets up the colours that you want each side to have in your mission. While you don't need to have one, it is probably a good idea. This is the code you need: \#\#teamcolours = { \[0\] = -- The player number { { -- Team Colour (White) 255.0, 255.0, 255.0, }, { -- Stripe Colour (Black) 0.0, 0.0, 0.0, }, -- Badge to display "DATA:badges""/kiith naabal.tga",  

{ -- Engine trail colour (I think. I haven't played with it)  

255.0,  
255.0,  
255.0,  

},  
"data:/effect/trails/hgn\_trail\_clr.tga",  

},  

}

  

The colours are set up as a Red, Green, Blue format. Each colour goes from 0 to 255. You need to have the '.0' after each number, or else it won't work. In Relic's "SCAR.pdf", it looks like decimals can also be used, instead, although I haven't tried it yet. I've also been having a problem with one team colour in my SP campaign... as soon as I work out what it is I'll update this if it needs it.

  
  
**Step Six: "m01.lua"**  
  

Open up "m01.lua". For this mission we are going to set it up so that if the player builds a scout, they will complete the mission. If they build an intercepter, then they will fail. Pretty sad mission - but it'll demonstrate points. We should also add in objectives so that the player knows what is going on.

  

**Setup:**

  

` -- Imports the library files dofilepath("Data:scripts\\SCAR\\SCAR_Util.lua")  `

\-- Sets the objectives  
obj\_prim\_newobj\_id = 0

  

We are setting a global constant called **ob\_prim\_newobj\_id**, so that we can refer to it at any point (just makes code tidier and easier to read).

  
  

**Entry point:**

  

`function OnInit()`

\-- Adds the Rule\_Init  
Rule\_Add("Rule\_Init")

  

\-- OnInit isn't a rule so there is no need to remove it  

end

  

The **[OnInit](http://wiki.hw2.info/OnInit/edit "Create this page")** function is a required function. This is where the game starts off.

  
  

**Initialization of gamerules:**

  

`function Rule_Init()`

\-- Does one of those fancy Intel-tell-the-player-whats-going-on  
Event\_Start( "IntelEvent\_Intro" )

  

\-- Makes it easy on the player and gives them fighter production  
SobGroup\_CreateSubSystem("MotherShip", "FighterProduction")

  

\-- Tells the Mothership to exit hyperspace  
SobGroup\_ExitHyperSpace ("MotherShip", "Mothership\_EnterVolume")

  

\-- Sets up the Win and Lose conditions  
Rule\_Add( "Rule\_Player\_Wins" )  
Rule\_Add( "Rule\_Player\_loses" )

  

\-- We only want this rule to play the once. So, remove it now.  
Rule\_Remove( "Rule\_Init" )  

end

  
  

**Player Win Conditions:**

  

`function Rule_Player_Wins()`

\-- Checks to see if the player has a squadron of Scouts  
if (Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping( 0, "hgn\_scout" ) ) \> 0 then  

\-- Updates the objective  
Objective\_SetState( obj\_prim\_newobj\_id, OS\_Complete )

  

\-- Removes the rule  
setMissionComplete( 1 )  

end  

end

  

**setMissionComplete(1)** is, as far as I can tell, the variable used in the **postMission** function for Mission 1 (in the "ascension.campaign" file).

  
  

**Player Lose Condition:**

  

`function Rule_Player_Loses()`

if (Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping( 0, "hgn\_interceptor" )) \> 0 then  

\-- Updates the objective  
Objective\_SetState( obj\_prim\_newobj\_id, OS\_Fail )

  

\-- Removes the rule  
setMissionComplete( 0 )  

end  

end

  

The mission will end as soon as a scout or interceptor is built and is under the control of the player.

  

The next thing to do is to set up the events. Events are generally used for cut scenes and the like.

  
  

**Introduction Intel Event:**

  

` -- The most important line Events = {}  `

Events.IntelEvent\_Intro =  
{  

{  

{ "Sound\_EnableAllSpeech( 1 )", }, { "Sound\_EnterIntelEvent()", },  
{ "Universe\_EnableSkip(1)", }, HW2\_LocationCardEvent( "Postmortem Tutorial", 5 ), }, { HW2\_Letterbox( 1 ), HW2\_Wait( 2 ), }, { HW2\_SubTitleEvent( Actor\_FleetCommand, "Welcome to my test mission", 5 ), }, { HW2\_Wait( 1 ), }, { { "obj\_prim\_newobj\_id = Objective\_Add( 'Scout building', OT\_Primary )", },  
{ "Objective\_AddDescription( obj\_prim\_newobj\_id, 'Description')", }, HW2\_SubTitleEvent( Actor\_FleetIntel, "Build a scout squadron to win the mission", 4 ), }, { HW2\_Wait( 1 ), }, { HW2\_Letterbox( 0 ), HW2\_Wait( 2 ), { "Universe\_EnableSkip(0)", },  
{ "Sound\_ExitIntelEvent()", }, }, }\#\# Once again, my knowledge is pretty limited when it comes to events, ATM. It's a case of playing around with what is there. \*\*\_\_Step Six: "m02.lua"\_\_\*\* Because I am lazy - and because I really only want to show one more thing in the "mission.lua" files - copy and paste the contents of "m01.lua" into "m02.lua". Then, change: \#\#-- Makes it easy on the player and gives them fighter production SobGroup\_CreateSubSystem("[MotherShip](http://wiki.hw2.info/MotherShip/edit "Create this page")", "[FighterProduction](http://wiki.hw2.info/FighterProduction/edit "Create this page")") -- Tells the Mothership to exit hyperspace SobGroup\_ExitHyperSpace ("[MotherShip](http://wiki.hw2.info/MotherShip/edit "Create this page")", "Mothership\_EnterVolume")\#\# to: \#\#sobGroup\_LoadPersistantData("Hgn\_Mothership") Players\_Flagship = "[PlayerStartPoint](PlayerStartPoint.html)" SobGroup\_Create(Players\_Flagship) SobGroup\_FillShipsByType(Players\_Flagship, "Player\_Ships0", "Hgn\_Mothership")\#\# This loads the fleet from the last mission into the current mission. The ship name can be \#\#hgn\_mothership\#\#, \#\#hgn\_battlecruiser\#\# or \#\#hgn\_carrier\#\# (probably works for the Vaygr equivalents, as well, but am not sure). This essentially tells the ships to parade around the named vessel. You'll also need to change the following line so that you can see that it actually happens. Change: \#\#if (Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping( 0, "hgn\_scout" ) ) \> 0 then\#\# to: \#\#if (Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping( 0, "hgn\_scout" ) ) \> 1 then\#\# At this point you should be able to run the SP campaign with the \*\*-overrideBigFile\*\* switch. Just go to the single player menu and play away. ''Note: if you are creating a new campaign instead of overriding the Ascension campaign, then (in order to play the campaign) you will have to change your Homeworld 2 shortcut so that it looks something like this: ..."Homeworld2\\Bin\\Release\\Homeworld2.exe" -campaign -startingLevel The campaign should then immediately start on the specified level.'' \*\*\_\_Step Seven: Localizing Missions\_\_\*\* Earlier I mentioned the "datfiles.lua" in each of the mission directories. In "M01\\datfiles.lua", add: \#\#Dictionaries = { { name = "locale:campaign\\\\ascension\\\\m01\\\\m01.dat", }, }\#\# In "M02\\datfiles.lua", add: \#\#Dictionaries = { { name = "locale:campaign\\\\ascension\\\\m02\\\\m02.dat", }, }\#\# Now that this is done, we need to go to the "locale\\English\\campaign\\ascension\\m01\\" directory and create the "m01.dat" file. Add these lines to the file: \#\#filerange 8000 8999 rangestart 8000 8999 ""Strings for m01.dat  

8000 Welcome to my localised test mission.

  

rangeend

  

The range 8000 to 8999 is reserved for Community mods - so there is no danger of screwing anything else up.

  

Now, Fleet Command will say (it won't say it literally) "Welcome to my localized test mission" if we change this line in the "m01.lua":  

`HW2_SubTitleEvent( Actor_FleetCommand, "Welcome to my test mission", 5 ),`

  

to:  

`HW2_SubTitleEvent( Actor_FleetCommand, "$8000", 5 ),`

  

However, if the locale is set to French, then Fleet Command will say "$8000", instead. This is because, although we set up the English version of the "m01.dat" file with the $8000 string, we haven't (in this case) set up one for the French language. To sort this out, you need to create another "m01.dat" for each language you want to cater to.  
Note: for additional information on creating localizations, refer to the [Localizations Tutorial](TutorialLocalization.html).

  
  
**Step Eight: Localising the Mission Selection**  
  

For each language you are supporting, you need to create a "ui.ucs" file in the "locale\\English\\", "locale\\French\\", "locale\\Braille\\" or "locale\\whatever\\" directory.

  

However, this file also contains the strings necessary to create all of the Main Menu UI components. If we dont have them then the user will have to navigate around the menu system by memory. To get around this we need to copy the entire "ui.ucs" file and then add our mission selection strings (Mission Name, Description, etc) to the end of the file.

  

The easiest way is to uncompress "English.big" using the archive tool and then copy/alter the file. To do this, follow the following steps:  
  

Copy the "archive.exe" file to your "[Homeworld2](Homeworld2.html)\\Data\\" directory.

In a command prompt window, change to your "[Homeworld2](Homeworld2.html)\\Data\\" directory.

Type: archive -a English.big -e \<whereYouWantToExtractItTo\>

Then, copy & paste the "ui.ucs" file to the "Data\\locale\\English\\" directory.

Open it with Notepad (or whatever text editor you use) and add your data strings at the end.

  

In our case we add the line:  

`8000 Witty and informative description of the first mission.`

  

In the "ascension.campaign" file, change:  

`description = "The first Postmortem mission",`

  

to:  

`description = "$8000",`

  

If you want any of the other supported languages you are going to have to use the archive tool to unpack the "\<languagename\>.big" file located in the "Data\\" directory. However, as far as I can tell, Homeworld 2 only installs one language ".big" file.

  
  
**Step Nine: Coming Soon�**  
  
  
**Things Left to Do**  

Editing the AI  
Using [ReferenceFleets](ReferenceFleets.html)

  
  
**Conclusion**  
  

I hope this is of help to people thinking about starting a single player campaign. If there are any errors (blatent or not) tell me and I'll fix them.

  
  
**Related Pages:**  

[Discussion](http://forums.relicnews.com/showthread.php?s=&threadid=21997)![http://forums.relicnews.com/showthread.php?s=\&threadid=21997](http://wiki.hw2.info/images/url.png)

[Tutorials](Tutorials.html)

[RDN Tools](RDNTools.html)

[How to Add Language Localizations to HW2](TutorialLocalization.html)

There are 3 comments on this page. \[[Display comments](http://wiki.hw2.info/TutorialCampaign?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialCampaign/history "Click to view recent edits to this page") :: [2007-09-03 22:41:41](http://wiki.hw2.info/TutorialCampaign/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialCampaign/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1779 seconds
