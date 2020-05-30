Homeworld 2 : [VariableProfilePlayerConfig](VariableProfilePlayerConfig.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

From "bin\\profiles\\profile\<n\>\\playercfg.lua".  
  

-----

  
version integer  
GameSettings table  

\<sGameRuleName\> table  

\<sSettingName\> value depends on the setting

lastmplevel table: char IDs (integers)  
lastcampaign string: name of campaign  
\<sCampaignName\> table  

started integer: first-played mission  
scenario integer: currently-selected mission  
maxmission integer: last-played mission  
mostrecentsave string: most recent save-game name

PlayerSlots table  

\[\<iPlayerID\>\] table  

difficulty integer  
team integer  
race integer  
open integer  
position integer

CPUSettings table  

\[\<iPlayerID\>\]  

emblem string: path to "\*.tga" file.  
stripecolour table: RGB components (integers: 0 to 255)  
teamcolour table: RGB components (integers: 0 to 255)

animatics table  

unlocked table: strings paths to animatics "\*.lua" files

lastmpgamerules table: char IDs (integers)  
PlayerSetup table  

record = 0 boolian  
stripecolour table: RGB components (integers: 0 to 255)  
teamcolour table: RGB components (integers: 0 to 255)  
emblem string: path to "\*.tga" file  
colorswatches table  

\[\<iIndex\>\] table: RGB components (integers: 0 to 255)  

taskbar integer  
chatname string: alias of player

Options table  

FXOptions table  

lightLOD boolian  
weaponFX boolian  
damageFX boolian  
distanceFog boolian  
shadows boolian  
hyperspaceQuality boolian  
goblins boolian  
backgrounds boolian  
autoLOD boolian  

AudioOptions table  

musicVolume float: 0 to 1  
sfxChannels integer  
speechVolume float: 0 to 1  
uiVolume float: 0 to 1  
sfxVolume float: 0 to 1  
soundQuality float: 0 to 1  
voiceFrequency float: 0 to 1  
enableSelectionSpeech boolian  
enableBattleChatter boolian  

ControlsOptions table  

keys table  

VideoOptions table  

textureQuality unknown number  
minLOD integer  
screenResolutionW integer  
screenResolutionH integer  
maxLOD integer  
anisotropicFiltering boolian  
enableVsync boolian  
shadowResolution boolian  

GameplayOptions table  

enableMilitary boolian  
enablePan boolian  
enableRightClickMenu boolian  
enableNLIPS boolian  
mouseSensitivity float: 0 to 1  
orderFeedbackDelay float

lastsplevel table: char IDs (integers)  
warnings table

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableProfilePlayerConfig?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableProfilePlayerConfig/history "Click to view recent edits to this page") :: [2006-04-24 23:25:14](http://wiki.hw2.info/VariableProfilePlayerConfig/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableProfilePlayerConfig/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1059 seconds
