Homeworld 2 : [CommandLineParameters](CommandLineParameters.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Homeworld2.exe Command-Line Parameters**  
  
**Instructions** (from the [HW2 Modding FAQ](FAQModding.html))  

Go to the directory where you installed Homeworld 2 and go to the "\\bin\\release\\" folder and find the file called "homeworld2.exe"

  

Example:  

`"c:\program files\sierra\homeworld2\bin\release\homeworld2.exe"`

  

Right-click on this file and select **Create Shortcut** from the drop-down menu.  
After you do this there should be a new icon at the end of the list called "homeworld2.exe". Right-click on that icon and select **Cut** from the menu.  
Now, close all the windows you opened and right-click on any open space on your desktop. Select **Paste** from the drop-down menu. Now, you should have an icon on your desktop that says "Homeworld2.exe".  
Right-click on this icon again and click on **Properties** from the drop down menu. Find the target line, which should look something like this (with quotes):  

`"c:\program files\sierra\homeworld2\bin\release\homeworld2.exe"`

  

At the end of this line add a space and then "-overrideBigFile" (without quotes). So, in the end your target line will look like this:  

`"c:\program files\sierra\homeworld2\bin\release\homeworld2.exe" -overrideBigFile`

  

Finally, click on the **Ok** button.

  

-----

  
**Verified**  

  - \-overrideBigFile Enables the data folder on the disk to be loaded over any data in the .big files.
  - \-locale \<language\> Loads the specified \<language\>.big instead of English.big (or whatever language version you have.)
  - \-mod \<modification.big\> Loads \<modification.big\> after the other .big files are loaded, this **implies** -overrideBigFile.
  - \-luatrace Lua debugging will be outputted to hw2.log.
  - \-w \<width\> Screen resolution width, has to be used in conjunction with correct height.
  - \-h \<height\> Screen resolution height, has to be used in conjunction with correct width.
  - \-d \<int\> Unknown, likely BPP.-depth?
  - \-refresh \<refresh rate\> Changes the refresh rate. Set it to your desktop resolution and refresh rate for quick alt-tabbing.
  - \-fullscreen Enables fullscreen view.
  - \-windowed Enables windowed view. (-- seems to also display debug errors as popups - Tamerlane)
  - \-debug Unknown. but confirmed disabled by relic
  - \--useRandomSeed Used to eliminate MP sync errors. probably deprecated with 1.1 patch
  - \-dumpPlayBalanceStats Unknown, something to do with multiplayer.
    Outputs a CSV file containing additional end-of-game stats to the "\\Bin\\LOGFILES\\" directory. -Mikail  
    Causes the game to lock up when entering Gamespy. -Mikail  
  - \-quickLoad Appears to load HW2 without alot of graphical 'perks', textures being one of them -Tamerlane
  - \-port \<port number\> Force Homeworld 2 to use the given port.
  - \-freeMouse In windowed mode free the mouse from being constrained by the window boundaries.
  - \-noInt3 turns off debug code which exits the game with an error.-What? Use proper grammar please.
  - \-lowTex Unknown.
  - \-datapath \<path\> Sets the data path, where data will be loaded from. (Internally, by default, it is ..\\..\\Data\\)
  - \-filelog Unknown.
  - \-logfiles \<path?\> Unknown.
  - \--produceHODMemoryInfo Unknown.
  - \-ssBW Take black & white screenshots.
  - \-ssBoth Take black & white, and colour screenshots.
  - \-ssTGA Take screenshots in TGA format.
  - \-ssJPG Take screenshots in JPG format.
  - \-ssNoLogo Take screenshots without logo.
  - \-startFleet \<int\> The files in the scripts\\startingfleets directory are Hiigaran00.lua and Vaygr00.lua. Create new ones with different contents called Hiigaran01.lua and Vaygr01.lua. Now you can use the -startFleet 0 or -startFleet 1 to switch between the starting lineups.
  - \-superTurbo Makes the in-game timer go **very** fast. (Eg, the Hiigaran Mothership moves about the same speed as a Hiigaran Fighter in normal speed.)
  - \--bgSim Unknown.
  - \-noS3TC Disables S3 Texture Compression.
  - \-noDisplayLists Disables display lists.
  - \-nopbuffer Disables pixel buffer. effectivly disables shadows
  - \-noRenderToTexture Unknown.
  - \-noRenderToDepthTexture Unknown. crashes during load?
  - \-noSoundData Unknown.
  - \-nosound Runs the game without sound. Useful if trying to rule out sound problems.
  - \-noRender Disables display rendering.
  - \-texLoadNoROT Sets preference of 2D DDS and TGA resources over ROTs
  - \-texLoadPreferROT Sets preference of 2D ROT resources over DDS and TGA resources
  - \-texLoadMostRecent Sets preference of 2D resources via file date?
  - \-texLoadAlwaysROT Forces loading of ROT files
  - \-noMipMap Disables mip-mapping. does not seem to work -EJ
  - \-hardwareCursor enable hardware cursor.
  - \-fragment\_program \<int\> Seems to disable scar and utility scripts in some cases
  - \-nv\_reg\_combiners2 \<int\> Unknown. Nvidea shader spec for old cards -SC
  - \-nv\_reg\_combiners\_up \<int\> Unknown. Nvidea Shader spec only -SC
  - \-nv\_reg\_combiners \<int\> Unknown. Nvidea shader all of above Nvidea cards
  - \-env\_combine\_up \<int\> Unknown. ATI range cards -SC
  - \-ATI\_combine3 \<int\> Unknown. ATI range cards -SC
  - \-env\_combine4 \<int\> Unknown. ATI range cards -SC
  - \-env\_combine3 \<int\> Unknown. ATI Range Cards -SC
  - \-env\_crossbar2 \<int\> Unknown.
  - \-env\_combine2 \<int\> Unknown. ATI range cards -SC
  - \-GameRules \<str\> Brings the requested gamerule to the top of the list, in skirmishes and MP (handy if you're doing alot of editing). Requires the gamerule filename, without the extension.
  - \-gameendexec \<str\> Unknown.
  - \-scriptFile \<file?\> Unknown.
  - \-syncCheckingLevel \<int\> Unknown.
  - \-unitCapsMode \<str\> Unknown. Probably the name of a DATA:scripts/unitcaps .lua to load?
  - \-noVideoErrors Disables error messages caused by incompatible graphics cards, video settings, etc.
  - \-noMovies (or --noMovies?) Skips ALL movies, including story-related ones.
  - \-NoATITOSetting Turn off all ATI and TO (the graphics that appear over units in game). does not seem to work -EJ
  - \-noVBO Disables support for Vertex Buffer Objects. crashes during load ? - EJ
  - \-noHSClip Unknown.
  - \-noHSRender Unknown. May turn off Hyperspace effect rendering?
  - \-noBattleScar Unknown. May disable battle scar effects (scorch marks etc.)?
  - \-battleScar\_noHealthCap Unknown.
  - \-battleScar\_noTriCap Unknown.
  - \-syncCheckingLevel \<int\> Unknown.
  - \-noWinLose \<bool\> Unknown.
  - \-outOfSync \<int\> Unknown.
  - \-exec \<str\> Unknown.
    Probably executes commands through the command shell (e.g. MS-DOS), like the "execute" function. - Mikail  
  - \-notForPublic Displays the not for public display ui in game, from mission 3 onwards in the campain.
    There's a disabled UI screen called **NotForPublicDisplay**. Maybe they're related? - Mikail  
    Possibly, perhaps something related to Beta versions of [Homeworld2](Homeworld2.html)? - [Thought](ThoughtProcess.html)  
  - \-silentErrors Disables popup debug windows.
  - \-campaign \<campaign name\> Select a 'custom' campaign to be used (best used in combination with -startinglevel)
  - \-startinglevel \<level name\> Select a 'custom' level to load at start up (best used in combination with -campaign)

  
**Unverified**  

  - \-bunny
    As in, Easter Bunny? I thought I remembered a Relic developer mentioning something about this on the Relic forums soon after the game was released. -Mikail  
  - \-noShadowBatch
  - \-persist
  - \-Init \<?\>
  - \-load \<?\>
  - \-debugName \<?\>
  - \-movieRecord \<?\>
  - \-absCoord \<bool\>
  - \-movieFPS \<float\>

  

-----

  
**More** (thanks to [SnakeChiken](SnakeChiken.html))  
  
**Graphics**  

  - \-800 800x600 Resolution
  - \-640 640x480 Resolution
  - \-1024 1024x768 Resolution
  - \-1280 1280x1024 Resolution It is really 1280 x 980, if you want 1280x1024 (LCD) go to -w 1280 -h 1024
  - \-1600 1600x1200 Resolution
  - \-d8 8-bit Colours
  - \-d16 16-bit Colours
  - \-d24 24-bit Colours
  - \-d36 36-bit Colours
  - \-fullscreen Starts the game in a full screen - is on by default
  - \-window -w \#1 -h \#2 Starts the game in a window, resolution \#1x\#2
  - \-truecolour Uses 24-bit colour with sharper rendering
  - \-d3d Uses direct 3D
  - \-gl Forces [OpenGL](http://wiki.hw2.info/OpenGL/edit "Create this page")
  - \-device \<sw|fx|d3d\> Uses RGL device
  - \-boxes All ships become boxier
  - \-noBG No backgrounds are shown
  - \-sw Resets renderers to default settings
  - \-noFilter Disables bi-linear Filters
  - \-noSmooth Disables polygon smoothing - may improve game performace
  - \-disablePacking Disables the packed textures
  - \-niltextures Disables wallpapers
  - \-noborder Disables window borders
  - \-[NoFETextures](http://wiki.hw2.info/NoFETextures/edit "Create this page") Disables front-end textures
  - \-noshowdamage Ships will not show damage effects
  - \-stipple Stipples renderer alpha
  - \-docklines Shows docking lines - is on by default
  - \-gunlines Shows the target line - is on by default

  
**Sound**  

  - \-closeCaptioned Subtitled Cutscenes
  - \-dsound Uses direct sound driver
  - \-noSpeech Disables all voices
  - \-reversestereo Reverses stereo - Left becomes Right and vice versa
  - \-waveout Output converted to WAV

  
**Debug**  

  - \-debug Debug mode - useful after a crash
  - \-nodebugInt Disables 3rd Mode Error
  - \-intonsync Makes an integer 3 when a sync. error occurs
  - \-gatherstats Gathers statistics
  - \-heap (x) Global memory size heap setter - set (x) to a number - in MB
  - \-lightlines Light lines are shown in debug mode
  - \-textfeedback All feedback you recieve is stored in a text file in the main HW2 directory
  - \-luatrace Logs scripting errors to ..\\Homeworld 2\\Bin\\Release\\[Hw2](http://wiki.hw2.info/Hw2/edit "Create this page").log

  
**Multiplayer & Logging**  

  - \-forceLAN Allows you to play a LAN game with other versions
  - \-logOn Enables the text files after a multiplayer match
  - \-logOff Disables Multiplayer Logs
  - \-logonverbose Enables verbose logging files
  - \-logfileloads Logs data files loaded
  - \-aiplayerlog Logs AI player data in text files
  - \-captaincyLogOff Disables end-of-match text reports
  - \-captaincyLogOn Enables the text files after a battle
  - \-statlogon Enables the Stats text files - use in conjunction with the above cheat.

  
**Demos**  

  - \-demorecord Records a demo - used in conjunction with the above cheat
  - \-demoplay Plays a demo
  - \-packetrecord Records packets during multiplayes skirmishes - used in conjunction with the above cheat
  - \-packetplay Plays packet recordings
  - \-debugsync Records packets and auto-saves frequently

  
**AI**  

  - \-determcompplayer Computer players are more determined - makes for harder matches
  - \-noretreat Disables AI retreat tactics
  - \-noCompPlayers Eliminates all CPU players

  
**Miscellany**  

  - \-locale \<language\> Loads \<language\>.big instead of the default language (e.g. English.big)
  - \-mod \<modfile.big\> Loads \<modfile.big\> as an additional \*.big file.
  - \-disableAVI Auto-skips all cutscenes
  - \-disableKatmai Disables KNI
  - \-forcekatmai Use KNI
  - \-nohint Disables the hints from the SM
  - \-slowblits Enables slow screen blips
  - \-smCentreCamera Focuses the camera at the center of the map when Home is pressed
  - \-testNIS NIS testing
  - \-testnisscript NIS testing using the SCRIPT files
  - \-noMinimise Overrides Alt+Tab command when process is running
  - \-noPause The game will not be auto-paused when Alt+Tab or the [WinKey](http://wiki.hw2.info/WinKey/edit "Create this page") is pressed.
  - \-freemouse Use F11 to toggle edge-of-screen pan (overrides all Function commands)
  - \-overridebigfile Overrides BIG files - for mods
  - \-ignorebigfiles Same as above
  - \-cdpath x: path Sets path to CD - x is name of CD drive
  - \-prepath x:path Sets path to open files - x is name of drive

  
**Unverified**  

\-r2DDebug

\-ssSetSuperSample

\-ssSetCompression

\-skeletonShip

\-dp8sim

\-dpsim

\-conin

\-maxplayers \< \>

\-saveOutputFile

\-bgSim

\-todo (load defaults from teamcolours.lua)

\-starfield

\-luaplayer\_console

 Comments \[[Hide comments/form](http://wiki.hw2.info/CommandLineParameters?show_comments=0)\]

Updated -nosound 10-05-03

\-- [NickersonM](NickersonM.html) (2003-10-05 04:19:04)

Updated -noS3TC and -noMipMap 09/10/03 (US: 10/09/03)

\-- [ScauturaCLC](ScauturaCLC.html) (2003-10-09 09:06:09)

Added -dumpPlayBalanceStats and --useRandomSeed, moved -gameendexec to verified list.

\-- [ThoughtProcess](ThoughtProcess.html) (2003-10-17 20:41:22)

Moved a lot more stuff from Unverified to Verified. =O

\-- [ThoughtProcess](ThoughtProcess.html) (2003-10-17 20:50:38)

Added campaign and starting level

\-- asn-npk-57d7.adsl.wanadoo.nl (2004-03-02 17:07:02)

Added definations for ATI\_combine and nv command lines

\-- belf-cache-3.server.ntli.net (2006-02-25 03:18:12)

[Page History](http://wiki.hw2.info/CommandLineParameters/history "Click to view recent edits to this page") :: [2007-08-21 00:59:24](http://wiki.hw2.info/CommandLineParameters/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/CommandLineParameters/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [ThoughtProcess](ThoughtProcess.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.2500 seconds
