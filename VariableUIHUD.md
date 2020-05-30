Homeworld 2 : [VariableUIHUD](VariableUIHUD.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**HUD Variables** This stuff is taken directly from "hud.lua"  
  
**Variables**  

  - SelectionListWindow\_fontName (not the filename) font name used to display string in the selection list window
  - SelectionListWindow\_dropShadowID drop shadow ID (ie: none = 0)
  - SelectionListWindow\_selectionColour font colour of the selection (neutral)
  - SelectionListWindow\_friendlyShipColour pan box: font colour of the friendly ship
  - SelectionListWindow\_allyShipColour pan box: font colour of the ally ship
  - SelectionListWindow\_enemyShipColour pan box: font colour of the enemy's ship
  - SelectionListWindow\_seizableShipColour pan box: font colour of seizable ship
  - SelectionListWindow\_resourceColour pan box: font colour of resources
  - SelectionListWindow\_isUpperCase display the name in upper case or if false use the default name
  - HotkeyGroup\_fontName (not the filename) font name used to display string in the hotkey group window
  - HotkeyGroup\_dropShadowID drop shadow ID (ie: none = 0)
  - HotkeyGroup\_shipInsideColour font colour when there's ship inside the group
  - HotkeyGroup\_noShipInsideColour font colour when there's NO ship inside the group
  - HotkeyGroup\_numberGroupIcons number of group icon on screen
  - UtilityWindow\_HeaderFontName font name used to display string (not the filename)
  - UtilityWindow\_HeaderDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_HeaderFontColour font colour
  - UtilityWindow\_HeaderIsUpperCase display the name in upper case or if false use the default name
  - UtilityWindow\_HeaderIndent indent for all headers in the menu
  - UtilityWindow\_ClassFontName font name used to display string (not the filename)
  - UtilityWindow\_ClassDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_ClassFontColour font colour
  - UtilityWindow\_ClassIsUpperCase display the name in upper case or if false use the default name
  - UtilityWindow\_ClassIndent indent for all classes in the menu
  - UtilityWindow\_ItemIndent indent for all items in the menu
  - UtilityWindow\_BuildFontName font name used to display string (not the filename)
  - UtilityWindow\_BuildDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_BuildFontColour font colour
  - UtilityWindow\_BuildIsUpperCase display the name in upper case or if false use the default name
  - UtilityWindow\_LaunchFontName font name used to display string (not the filename)
  - UtilityWindow\_LaunchDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_LaunchFontColour font colour
  - UtilityWindow\_LaunchIsUpperCase display the name in upper case or if false use the default name
  - UtilityWindow\_LaunchOptionIsUpperCase display the name in upper case or if false use the default name
  - UtilityWindow\_UpgradeFontName font name used to display string (not the filename)
  - UtilityWindow\_UpgradeDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_UpgradeFontColour font colour
  - UtilityWindow\_UpgradeIsUpperCase display the name in upper case or if false use the default name
  - UtilityWindow\_AutoLaunchFontName (not the filename) font name used to display string's description in the ship info window
  - UtilityWindow\_AutoLaunchDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_AutoLaunchFontColour font colour
  - UtilityWindow\_CapacityFontName (not the filename) font name used to display string's description in the ship info window
  - UtilityWindow\_CapacityDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_CapacityFontColour font colour
  - UtilityWindow\_ActionsIsUpperCase display the name in upper case or if false use the default name.

  
**[ChatOption](http://wiki.hw2.info/ChatOption/edit "Create this page"), Alliance and Connection**  

  - UtilityWindow\_ChatOptionFontName (not the filename) font name used to display string's description in the ship info window
  - UtilityWindow\_ChatOptionDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_ChatOptionFontColour font colour
  - UtilityWindow\_PlayersFontName font name used to display string (not the filename)
  - UtilityWindow\_PlayersDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_PlayersFontColour font colour
  - UtilityWindow\_AllianceFontName font name used to display string (not the filename)
  - UtilityWindow\_AllianceDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_AllianceFontColour font colour
  - UtilityWindow\_ConnectionFontName font name used to display string (not the filename)
  - UtilityWindow\_ConnectionDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_ConnectionFontColour font colour
  - UtilityWindow\_ItemMenuGreyedOutFontName font name used to display string (not the filename)
  - UtilityWindow\_ItemMenuGreyedOutDropShadowID drop shadow ID (ie: none = 0)
  - UtilityWindow\_ItemMenuGreyedOutFontColour colour used to displayed greyed out item in the menu
  - ShipInfoWnd\_descriptionFontName (not the filename) font name used to display string's description in the ship info window
  - ShipInfoWnd\_descriptionDropShadowID drop shadow ID (ie: none = 0)
  - ShipInfoWnd\_descriptionColour font colour
  - ShipInfoWnd\_descriptionIsUpperCase display the name in upper case or if false use the default name
  - ShipInfoWnd\_shipCostFontName (not the filename) font name used to display string's description in the ship info window
  - ShipInfoWnd\_shipCostDropShadowID drop shadow ID (ie: none = 0)
  - ShipInfoWnd\_shipCostColour font colour
  - EventWindow\_defaultColour colour used to display an expired event
  - EventWindow\_expiredColour colour used to display an expired event
  - EventWindow\_priorityLowColour colour used to display a low priority event
  - EventWindow\_priorityMediumColour colour used to display a medium priority event
  - EventWindow\_priorityHighColour colour used to display a high priority event
  - EventWindow\_chatPrivateColour colour used to display a private chat message
  - EventWindow\_chatAllyColour colour used to display a chat message for allies
  - EventWindow\_chatPublicColour colour used to display a public chat message
  - ChatWindow\_chatLineTimeOut time out before moving up all lines in the chat window
  - UtilitySystemWnd\_shipInfoWndTimePop delay in milliseconds before displaying the ship info window
  - AllianceWnd\_delayInFrameBetweenWnd delay in universe frame before showing the next alliance window
  - AllianceWnd\_xferRUsErrorColour colour used when the RUs entered are higher thab what the player has

  
**Command Buttons**  
*"[CommandButton](http://wiki.hw2.info/CommandButton/edit "Create this page") index: 0 to N. Set in Flash. Each [CmdButton](http://wiki.hw2.info/CmdButton/edit "Create this page") in flash must have a unique number, starting at 0 to max number of flash button. -1 can be used to specify an unused button. The button order in flash is 0, 1, 2, 3, 4, 5, 6, 7. Special case: The [SpecialButton](http://wiki.hw2.info/SpecialButton/edit "Create this page") is used to display many 'special action' button on the same button. Only one button can be displayed at a time if there's no conflict (ie: only one button is available or active), among all the special buttons. Otherwise the default [SpecialButton](http://wiki.hw2.info/SpecialButton/edit "Create this page") texture would be displayed (a neutral button). To specify the original [SpecialButton](http://wiki.hw2.info/SpecialButton/edit "Create this page"), use the same index number has for specialCmdButtonIndex. Base textures for command buttons (i.e., 'attack\_Neutral.tga', 'attack\_Active.tga', 'attack\_Available.tga') are stored in 'ui/frontEnd/inGame/hud/cmdButton'."*  
  

attackCmdButtonIndex

dockCmdButtonIndex

guardCmdButtonIndex

moveCmdButtonIndex

patrolCmdButtonIndex

recycleCmdButtonIndex

specialCmdButtonIndex

stopCmdButtonIndex

resourceCmdButtonIndex

waypointCmdButtonIndex

landCmdButtonIndex

detachCmdButtonIndex

attackBaseTextureName

dockBaseTextureName

guardBaseTextureName

moveBaseTextureName

patrolBaseTextureName

recycleBaseTextureName

specialBaseTextureName

stopBaseTextureName

waypointBaseTextureName

landBaseTextureName

detachBaseTextureName

specialBaseTextureName

resourceBaseTextureName

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableUIHUD?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableUIHUD/history "Click to view recent edits to this page") :: [2007-09-03 22:45:52](http://wiki.hw2.info/VariableUIHUD/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableUIHUD/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.1020 seconds
