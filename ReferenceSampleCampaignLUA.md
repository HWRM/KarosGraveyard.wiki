Homeworld 2 : [ReferenceSampleCampaignLUA](ReferenceSampleCampaignLUA.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**Reference Sample Campaign Mission ".lua" File**  
Here's a cleaned-up version of Mission 1's ".lua" file. The event tables have been tidied up, and the Localization IDs have been replaced with their respective dialogue strings. This should make it easier for you to figure out what's going on.  
  

\-- LuaDC version 0.9.19  
\-- 2/9/04 5:54:10 PM  
\-- LuaDC by Age2uN  
\-- on error send source file (compiled lua) and this outputfile to Age2uN@gmx.net  
\--  
dofilepath("data:scripts/SCAR/SCAR\_Util.lua")  
obj\_prim\_beginharvesting\_id = 0  
obj\_prim\_buildfightersubsystem\_id = 0  
obj\_prim\_buildtwointerceptors\_id = 0  
obj\_prim\_researchplasmabomb\_id = 0  
obj\_prim\_buildtwobombers\_id = 0  
obj\_prim\_defeatvaygratchimera\_id = 0  
obj\_prim\_movetochimera\_id = 0  
obj\_prim\_destroyvaygrgates\_id = 0  
obj\_prim\_protectmothership\_id = 0  
ping\_resource\_operation\_id = 0  
ping\_targetdrones\_id = 0  
ping\_vaygrbombers\_id = 0  
ping\_vaygrhyperspacegate\_waveone\_id =  
{  
    0,  
    0,  
    0,  
    0,  
}  
g\_eventisdone = 1  
g\_now\_time = Universe\_GameTime()  
g\_playerID = Universe\_CurrentPlayer()  
g\_pointer\_default = 0  
g\_waitID = 0  
g\_MSAttackersGate = 0  
g\_WaveOne\_AttacksIssued = 0  
g\_WaveOne\_HyperspaceIssued = 0  
g\_WaveOne\_GatesDestroyed = 0  
g\_WaveTwo\_HyperspaceIssued = 0  
g\_WaveTwo\_AttacksIssued = 0  
g\_WaveTwo\_OutpostHyperspaceIssued = 0  
g\_WaveTwo\_OutpostAttacksIssued = 0  
g\_playerBegunPlasma\_id = 0  
g\_gatesdeployed\_id = 0  
g\_playerBegunAttackBombers\_id = 0  
g\_gatedeployed = 0  
g\_mothershiplaunched = 0  
g\_gatejustopened = ""  
g\_dronecount = 0  
g\_probesdeployed = 0  
g\_save\_id = 0  
buildinginterceptors = 0  
g\_chimeradisabled = 0  
g\_healthofchimera = SobGroup\_HealthPercentage("Station\_Chimera")  
SobGroup\_Create("Vgr\_MothershipAttackers")  
g\_vaygrexithyperspace = 0  
g\_ipressed = 0  
g\_cpressed = 0  
g\_dpressed = 0  
g\_epressed = 0  
g\_apressed = 0  
g\_ppressed = 0  
g\_opressed = 0  
g\_lpressed = 0  
g\_drone =  
{ 0, 0, 0, 0, 0, 0, 0, 0, 0, }  
g\_dronemoved =  
{ 2, 2, 2, 2, 2, 2, 2, 2, 2, }  
g\_currentdronebeingswitched = 1  
WaveOne\_GateAttackers =  
{ 0, 0, 0, }  
g\_createattackers = 1  
Events =  
{}  
Events.intelevent\_beginharvesting =  
{  
    {  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        HW2\_LocationCardEvent("TANIS BASE - GREAT WASTELANDS", 4),  
    },  
    {  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnableAllSpeech( 1 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusonMothership", 3)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "This is Fleet Intelligence.", 5),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Our task is to analyze sensor data and generate mission objectives.", 8),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Before launching the Mothership we must conduct a series of trials to ensure all critical systems are operational.", 10),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Throughout these trials the Mothership will be running with a minimal crew, and will remain docked with Tanis.", 10),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Once these trials are complete, we will launch the Mothership and test the Hyperspace Core.", 10),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Sensors\_EnableCameraZoom( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_Toggle( 1 )\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "The first trial will test the Resourcing System.", 5),  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_FocusOnResources", 2 )\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Player\_FillShipsByType("tempSobGroup", 0, "Hgn\_ResourceCollector")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default1 = HW2\_CreateEventPointerSobGroup( "tempSobGroup" )\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "A Resource Collector is standing by.", 10),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default1 = HW2\_CreateEventPointerVolume( "vol\_Resources" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_beginharvesting\_id = Objective\_Add( "Begin Harvesting. Collect 700 RU's.", OT\_Primary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_beginharvesting\_id, "To collect Resources, select your Resource Collectors and then RIGHT-CLICK on Resource Containers.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[ping\_resource\_operation\_id = HW2\_PingCreateWithLabelPoint ( "Resource Operation.", "vol\_Resources" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Ping\_AddDescription(ping\_resource\_operation\_id, 0, "To Harvest, select a RESOURCE COLLECTOR and RIGHT-CLICK on the Resource Containers.")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Begin retrieval of resource containers at this location.", 10),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnCollector", 2 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        HW2\_Letterbox(0),  
        HW2\_Wait(2),  
        {  
            \[\[Sensors\_EnableCameraZoom( 1 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.intelevent\_subsystemconstruction =  
{  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "Resourcing Systems fully operational.", 8),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "Trial successful.", 5),  
    },  
    {  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        HW2\_Letterbox(1),  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Sensors\_EnableCameraZoom( 0 )\]\],  
            \[\[\]\],  
        },  
        {     
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnProdFacilities", 2)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "We will now test the Mothership's production capabilities.", 8),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[obj\_prim\_buildfightersubsystem\_id = Objective\_Add( "Build a Fighter Facility", OT\_Primary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_buildfightersubsystem\_id, "The FIGHTER FACILITY is a SUBSYSTEM.  You can find it in the Build Manager under the Fighters section.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[UI\_FlashButton("NewTaskbar", "btnBuild", -1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Rule\_Add( "Rule\_monitorBuildBtn" )\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Begin construction of a Fighter Facility subsystem.", 5),  
    },  
    {  
        HW2\_Letterbox(0),  
        HW2\_Wait(2),  
        {  
            \[\[Sensors\_EnableCameraZoom( 1 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.intelevent\_constructinterceptors =  
{  
    {  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        HW2\_Letterbox(1),  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Sensors\_EnableCameraZoom( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default = HW2\_CreateEventPointerSubSystem( "FighterProduction", "Mothership" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnFighterSub", 2)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "Fighter Facility Subsystem complete.",    5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "Engineering is online and ready for fighter production.", 5),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[UI\_FlashButton("NewTaskbar", "btnBuild", -1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Rule\_Add( "Rule\_monitorBuildBtn" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_buildtwointerceptors\_id = Objective\_Add( "Build a Squadron of Interceptors.", OT\_Primary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_buildtwointerceptors\_id, "Interceptors can be found in the Build Manager under the Fighter section.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_buildtwointerceptors\_id, "You can queue up multiple units by clicking on their icon multiple times.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Player\_UnrestrictBuildOption( g\_playerID, "Hgn\_Interceptor" )\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "To test basic combat capabilities, construct an Interceptor Squadron.", 5),  
    },  
    {  
        HW2\_Letterbox(0),  
        HW2\_Wait(2),  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_EnableCameraZoom( 1 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.intelevent\_movetochimera =  
{  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(4),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Stand by to begin combat trials.", 8),  
    },  
    {  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
    HW2\_Letterbox(1),  
    HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Sensors\_Toggle( 1 )\]\],  
            \[\[\]\],  
        },  
    HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnChimera", 2)\]\],  
            \[\[\]\],  
        },  
    HW2\_SubTitleEvent(Actor\_FleetIntel, "Perimeter Station Chimera will assist by providing target drones.", 10),  
    },  
    {  
        HW2\_Wait(1.5),  
    },  
    {  
        {  
            \[\[g\_pointer\_default = HW2\_CreateEventPointerVolume( "vol\_TargetDronesLocation" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_movetochimera\_id = Objective\_Add( "Use the Interceptors to destroy the target drones.", OT\_Primary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_movetochimera\_id, "Attack and Destroy the Target drones with the Interceptors.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_movetochimera\_id, "To attack, select the Interceptors, then RIGHT-CLICK on the enemy ships you wish to attack.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_movetochimera\_id, "To attack multiple targets, use BAND-BOX attack.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Rule\_AddInterval( "SwitchOwnerDrones", 0.5 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[ping\_targetdrones\_id = HW2\_PingCreateWithLabelPoint( "Target Drones", "vol\_TargetDronesLocation" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Ping\_AddDescription(ping\_targetdrones\_id, 0, "Use the INTERCEPTORS to destroy the Target Drones")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Ping\_AddDescription(ping\_targetdrones\_id, 1, "To attack, select the ships you want to attack with, then RIGHT-CLICK on the target.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Ping\_AddDescription(ping\_targetdrones\_id, 2, "To attack multiple targets, use BAND-BOX attack.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnDrones", 2)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "The drones are located here.", 8),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Player\_FillShipsByType("tempSobGroup",0,"Hgn\_Interceptor")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_FocusSobGroupWithBuffer("tempSobGroup",1000,10,2 )\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Use the Interceptors to destroy the Target Drones.", 8),  
        {  
            \[\[SobGroup\_FillShipsByType( "tempSobGroup", "Player\_Ships0", "Hgn\_Interceptor" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default = HW2\_CreateEventPointerSobGroup( "tempSobGroup"  )\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_Letterbox(0),  
        HW2\_Wait(2),  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_attackcomplete =  
{  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_AllShips, "The Critters are under attack.", 5),  
    },  
    {  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.intelevent\_perimiterbreached =  
{  
    {  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        {  
            \[\[Sensors\_Toggle( 1 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnVaygrBombers", 3)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Tanis is under attack\!", 8),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "All forces to combat alert. This is not a test.", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Interceptors have been launched from Chimera. The enemy must be eliminated.", 5),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default1 = HW2\_CreateEventPointerSobGroup("Vgr\_Bombers")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[ping\_vaygrbombers\_id = Ping\_AddSobGroup( "Vaygr Bombers", "anomaly", "Vgr\_Bombers" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Ping\_AddDescription(ping\_vaygrbombers\_id, 0, "Destroy the Vaygr Bombers using  Interceptors.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_defeatvaygratchimera\_id = Objective\_Add( "Defeat Vaygr forces at Chimera.", OT\_Primary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_defeatvaygratchimera\_id, "Destroy the Vaygr Bombers using  Interceptors.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_defeatvaygratchimera\_id, "To issue an Attack Order RIGHT-CLICK on the target you wish to attack.")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Order all Interceptors to destroy the Vaygr bombers.", 10),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default1)\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(0.4),  
    },  
    {  
        {  
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Letterbox(0),  
        HW2\_Wait(2),  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.autofocus\_premothershiplaunches =  
{  
    {  
        {  
            \[\[g\_eventisdone = 0\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(3),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "We are receiving a coded transmission from Hiigara:", 5),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_AllShips, "Tanis control, this is Angel Moon Station Jericho.", 10),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_AllShips, "A massive Vaygr invasion fleet is approaching the Homeworld system. Heavy casualties are expected.", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_AllShips, "The crew of the Mothership has begun evacuation and a rally point has been established.", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_AllShips, "$We have initiated defense procedures and are standing by for contact.", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "$The Homeworld is under attack.", 5),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_eventisdone = 1\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.autofocus\_mothershiplaunches =  
{  
    {  
        {  
            \[\[g\_eventisdone = 0\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_AllowPlayerOrders( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_AllowControl(0)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[SobGroup\_DeSelectAll()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusChimeraPostAttack", 2)\]\],  
            \[\[\]\],  
        },  
        HW2\_Letterbox(1),  
        HW2\_Wait(2),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Chimera Station is offline.", 8),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnMSAttackers", 2)\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(2),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "The Vaygr have breached the Tanis perimeter.", 8),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "The Mothership is under attack.", 8),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_MSLaunchCamera1", 4)\]\],  
            \[\[\]\],  
        },  
    HW2\_Wait(2),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "We cannot stay here any longer. Emergency Launch underway.", 5),  
    },  
    {  
        HW2\_Wait(2),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_Tanis, "Release crews stand by for emergency launch.", 5),  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_MSLaunchCamera2", 0)\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_Wait(2),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_Tanis, "Roger that Tanis.", 5),  
        {  
            \[\[FX\_PlayEffect( "ion\_cannon\_steam\_spray", "vol\_steam\_2", 4.0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[SobGroup\_Launch( "Mothership", "Tanis" )\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_Wait(6),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_Tanis, "Primary Couplings released...", 5),  
    },  
    {  
        HW2\_Wait(6),  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_MSLaunchCamera3", 20)\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_Tanis, "She's looking good...", 5),  
    },  
    {  
        HW2\_Wait(2),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_Tanis, "...greenline confirmed...", 5),  
    },  
    {  
        HW2\_Wait(3),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "The Mothership has cleared Tanis.", 5),  
    },  
    {  
        HW2\_Wait(3),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "We are away.", 5),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_AllowPlayerOrders( 1 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_AllowControl( 1 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_eventisdone = 1\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.intelevent\_chimeraissafe =  
{  
    {  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Sensors\_Toggle( 1 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnIncomingEnemy", 2)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default = HW2\_CreateEventPointerSobGroup("WaveOne\_Gate\_1b")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default1 = HW2\_CreateEventPointerSobGroup("WaveOne\_Gate\_2b")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default2 = HW2\_CreateEventPointerSobGroup("WaveOne\_Gate\_3b")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[g\_pointer\_default3 = HW2\_CreateEventPointerSobGroup("MothershipAttackers")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Multiple enemy reinforcements detected.", 8),  
    },  
    {  
        {  
            \[\[Timer\_Start( 0, 120 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Timer\_Pause( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Subtitle\_TimeCounter( 0, 40521 )\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "$40691", 8),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Begin construction of Bombers immediately to deal with this new threat.", 8),  
    },  
    {  
        {  
            \[\[Camera\_FocusSobGroupWithBuffer( "MothershipAttackers", 3000, 10, 2 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[UI\_FlashButton("NewTaskbar", "btnBuild", 10)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_buildtwobombers\_id = Objective\_Add( "Build a Squadron of Bombers.", OT\_Secondary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_buildtwobombers\_id, "Bombers can be found in the Build Menu under the Fighter section.")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_protectmothership\_id = Objective\_Add( "Protect the Mothership", OT\_Primary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_protectmothership\_id, "Protect the Mothership.  It must NOT be destroyed.")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Bombers will be required to defend the Mothership.", 8),  
    },  
    {  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default2)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[EventPointer\_Remove(g\_pointer\_default3)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(0.5),  
    },  
    {  
        HW2\_Letterbox(0),  
        HW2\_Pause(0),  
        HW2\_Wait(2),  
        {  
            \[\[Timer\_Resume(0)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.intelevent\_moreincoming =  
{  
    {  
        HW2\_Wait(5),  
    },  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnGate", 2)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Priority alert\!", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "The Vaygr are using Hyperspace Gates.", 5),  
    },  
    {  
        HW2\_Pause(1),  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        HW2\_Letterbox(1),  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Sensors\_Toggle( 1 )\]\],  
            \[\[\]\],  
        },  
    HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "If they are not destroyed, the enemy can deploy reinforcements through them.", 8),  
    },  
    {  
        {  
            \[\[ping\_vaygrhyperspacegate\_waveone\_id\[1\] = HW2\_PingCreateWithLabel( "Vaygr Hyperspace Gate", "WaveOne\_Gate\_1b" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[ping\_vaygrhyperspacegate\_waveone\_id\[2\] = HW2\_PingCreateWithLabel( "Vaygr Hyperspace Gate", "WaveOne\_Gate\_2b" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[ping\_vaygrhyperspacegate\_waveone\_id\[3\] = HW2\_PingCreateWithLabel( "Vaygr Hyperspace Gate", "WaveOne\_Gate\_3b" )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_destroyvaygrgates\_id = Objective\_Add( "Eliminate the Vaygr Hyperspace Gates and the Vaygr Fighters.", OT\_Primary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_destroyvaygrgates\_id , "Use Bombers to destroy the Hyperspace Gates.")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "These gates must be destroyed.", 10),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Letterbox(0),  
        HW2\_Pause(0),  
        HW2\_Wait(2),  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(0)\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_buildattackbombers =  
{  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[obj\_prim\_buildtwobombers\_id = Objective\_Add( "Build a Squadron of Bombers.", OT\_Secondary )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Objective\_AddDescription( obj\_prim\_buildtwobombers\_id, "Bombers can be found in the Build Menu under the Fighter section.")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "$40610", 7),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "$40611", 7),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Begin construction of Bombers immediately to deal with this new threat.", 7),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_firstgatedestroyed =  
{  
    {  
        HW2\_Wait(2),  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Gate destroyed.", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Destroy all the remaining hyperspace gates.", 5),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_attackbombersdestroyed =  
{  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "We need more bombers to destroy the Vaygr Gates.", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Construct more Bomber Squadrons.", 5),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_chimerareporting =  
{  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_Chimera, "Attention Tanis Control. This is Chimera Station.", 5),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_Chimera, "We have multiple targets closing on vector three-fourteen.", 5),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_newbuildoptionsavailable =  
{  
    {  
        HW2\_Wait(10),  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "New build options available.", 5),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_ic =  
{  
    {  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "$40710", 5),  
    },  
    {  
        {  
            \[\[Sound\_ExitIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("")\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.intelevent\_mothershipjumps =  
{  
    {  
        {  
            \[\[Camera\_AllowControl(0)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_AllowPlayerOrders( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_EnableSkip(1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnterIntelEvent()\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_SetMuteActor("Fleet")\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[SobGroup\_SetAutoLaunch("Mothership", ShipHoldStayDockedAlways)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[SobGroup\_SetTactics("Player\_Ships0", PassiveTactics)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_EnableCameraZoom( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sensors\_Toggle( 0 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[SobGroup\_DeSelectAll()\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1),  
        HW2\_Letterbox(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "Long range sensors have detected multiple enemy signals converging on Tanis.", 8),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_mothershipHyperspace", 3)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetIntel, "All ships initiate docking procedures and stand by for Hyperspace.", 7),  
        {  
            \[\[SobGroup\_DockSobGroup( "Player\_Ships0", "Mothership")\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        HW2\_Wait(10),  
    },  
    {  
        HW2\_Wait(12),  
        {  
            \[\[g\_vaygrexithyperspace = 1\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Player\_InstantlyGatherAllResources( 0 )\]\],  
            \[\[\]\],  
        },  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnVaygrAttacking", 3)\]\],  
            \[\[\]\],  
        },  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "The Vaygr have arrived.", 7),  
    },  
    {  
        HW2\_Wait(8),  
    },  
    {  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_focusOnVaygrAttacking2", 0)\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(5),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "Emergency Hyperspace procedures initiated. Course set for the Homeworld.", 7),  
    },  
    {  
        HW2\_Wait(1),  
    },  
    {  
        HW2\_SubTitleEvent(Actor\_FleetCommand, "The Mothership must survive.", 7),  
        {  
            \[\[Camera\_Interpolate( "here", "camera\_MSActuallyEntersHS", 0)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[SobGroup\_EnterHyperSpaceOffMap( "Player\_Ships0" )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(6),  
    },  
    {  
        {  
            \[\[FX\_StartEvent( "Tanis", "Pyro" )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(3),  
    },  
    {  
        {  
            \[\[SobGroup\_TakeDamage( "Tanis\_Structure\_2",1)\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[Universe\_Fade( 1, 2 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(3),  
    },  
    {  
        HW2\_LocationCardEvent("MISSION SUCCESSFUL", 4),  
    },  
    {  
        HW2\_Wait(2),  
    },  
    {  
        {  
            \[\[Camera\_AllowControl(1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[setMissionComplete( 1 )\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.vaygrexithyperspace =  
{  
    {  
        {  
            \[\[SobGroup\_ExitHyperSpace("Vgr\_HyperspaceIn\_6", "vol\_Vgr\_HyperspaceExit\_6" )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1.5),  
    },  
    {  
        {  
            \[\[SobGroup\_ExitHyperSpace("Vgr\_HyperspaceIn\_2", "vol\_Vgr\_HyperspaceExit\_2" )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(0.1),  
    },  
    {  
        {  
            \[\[SobGroup\_ExitHyperSpace("Vgr\_HyperspaceIn\_5", "vol\_Vgr\_HyperspaceExit\_5" )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(0.5),  
    },  
    {  
        {  
            \[\[SobGroup\_ExitHyperSpace("Vgr\_HyperspaceIn\_1", "vol\_Vgr\_HyperspaceExit\_1" )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(0.8),  
    },  
    {  
        {  
            \[\[SobGroup\_ExitHyperSpace("Vgr\_HyperspaceIn\_3", "vol\_Vgr\_HyperspaceExit\_3" )\]\],  
            \[\[\]\],  
        },  
        HW2\_Wait(1),  
    },  
    {  
        {  
            \[\[SobGroup\_ExitHyperSpace("Vgr\_HyperspaceIn\_4", "vol\_Vgr\_HyperspaceExit\_4" )\]\],  
            \[\[\]\],  
        },  
    },  
}  
Events.speechevent\_playerloses =  
{  
    {  
        {  
            \[\[Sound\_EnableAllSpeech(0)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Universe\_AllowPlayerOrders( 0 )\]\],  
            \[\[\]\],  
        },  
        HW2\_Pause(1),  
        HW2\_Letterbox(1),  
        HW2\_Fade(1),  
        HW2\_Wait(2),  
    },  
    {  
        HW2\_LocationCardEvent("MISSION FAILED", 4),  
    },  
    {  
        {  
            \[\[Universe\_AllowPlayerOrders( 1 )\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[Sound\_EnableAllSpeech(1)\]\],  
            \[\[\]\],  
        },  
        {  
            \[\[setMissionComplete( 0 )\]\],  
            \[\[\]\],  
        },  
    },  
}  
function Rule\_PlaySaveGameLocationCard()  
    Subtitle\_Message("$3651", 3)  
    Rule\_Remove("Rule\_PlaySaveGameLocationCard")  
end  
  
function OnInit()  
    print("oninit issued")  
    Rule\_Add("Rule\_Init")  
    Rule\_Add("Animate\_MothershipDoorOpen")  
    Sound\_SetMuteActor("All\_")  
    Sound\_EnableAllSpeech(0)  
end  
  
function testit()  
    Event\_Start("autofocus\_mothershiplaunches")  
end  
  
function test1()  
    Event\_Start("intelevent\_mothershipjumps")  
    Rule\_Add("Rule\_VaygrEnterHyperspace")  
end  
  
function DisableMothership()  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense1", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense2", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense3", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense4", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense5", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense6", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense7", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense8", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense9", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense10", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense11", 0)  
    SobGroup\_ChangePower("Mothership", "Weapon\_HullDefense12", 0)  
    SobGroup\_CreateSubSystem("Mothership", "Hgn\_MS\_Module\_Research")  
    SobGroup\_SetSpeed("Mothership", 0.5)  
    Player\_GrantResearchOption(0, "SensorsDowngrade1")  
    Player\_GrantResearchOption(0, "SensorsDowngrade2")  
    Player\_GrantResearchOption(0, "SensorsDowngrade3")  
    SobGroup\_AbilityActivate("Mothership", AB\_Dock, 0)  
    SobGroup\_AbilityActivate("Mothership", AB\_Move, 0)  
end  
  
function Animate\_MothershipDoorOpen()  
    if  Universe\_GameTime()\>=1 then  
        SobGroup\_SetMadState("Mothership", "NIS00")  
        Rule\_Remove("Animate\_MothershipDoorOpen")  
    end  
  
end  
  
function Animate\_MothershipDoorClose()  
    if  Universe\_GameTime()\>=67 then  
        SobGroup\_SetMadState("Mothership", "NIS01")  
        Rule\_Remove("Animate\_MothershipDoorClose")  
    end  
  
end  
  
function skippingNIS()  
    SobGroup\_SetMadState("Mothership", "Normal")  
    UI\_UnBindKeyEvent(ESCKEY)  
    Rule\_Remove("Animate\_MothershipDoorClose")  
    Rule\_Remove("Animate\_MothershipDoorOpen")  
end  
  
function Rule\_monitorBuildBtn()  
    if  UI\_IsScreenActive("NewBuildMenu")==1 then  
        UI\_StopFlashButton("NewTaskbar", "btnBuild")  
        Rule\_Remove("Rule\_monitorBuildBtn")  
    end  
  
end  
  
function cheat\_i()  
    if  g\_ipressed\>1 then  
        g\_ipressed = 0  
    else  
        g\_ipressed = (g\_ipressed + 1)  
    end  
  
end  
  
function cheat\_c()  
    g\_cpressed = (g\_cpressed + 1)  
    print("c pressed")  
end  
  
function cheat\_d()  
    g\_dpressed = (g\_dpressed + 1)  
end  
  
function cheat\_e()  
    g\_epressed = (g\_epressed + 1)  
end  
  
function cheat\_a()  
    g\_apressed = (g\_apressed + 1)  
end  
  
function cheat\_p()  
    g\_ppressed = (g\_ppressed + 1)  
end  
  
function cheat\_o()  
    g\_opressed = (g\_opressed + 1)  
end  
  
function cheat\_l()  
    g\_lpressed = (g\_lpressed + 1)  
end  
  
function icdeadpeople()  
    if  g\_ipressed==1 then  
        if  g\_cpressed==1 then  
            if  g\_dpressed==2 then  
                if  g\_epressed==3 then  
                    if  g\_apressed==1 then  
                        if  g\_ppressed==2 then  
                            if  g\_opressed==1 then  
                                if  g\_lpressed==1 then  
                                    Event\_Start("speechevent\_ic")  
                                    g\_ipressed = 0  
                                    g\_cpressed = 0  
                                    g\_dpressed = 0  
                                    g\_epressed = 0  
                                    g\_apressed = 0  
                                    g\_ppressed = 0  
                                    g\_opressed = 0  
                                    g\_lpressed = 0  
                                end  
  
                            end  
  
                        end  
  
                    end  
  
                end  
  
            end  
  
        end  
  
    end  
  
end  
  
function Rule\_Init()  
    UI\_BindKeyEvent(IKEY, "cheat\_i")  
    UI\_BindKeyEvent(CKEY, "cheat\_c")  
    UI\_BindKeyEvent(DKEY, "cheat\_d")  
    UI\_BindKeyEvent(EKEY, "cheat\_e")  
    UI\_BindKeyEvent(AKEY, "cheat\_a")  
    UI\_BindKeyEvent(PKEY, "cheat\_p")  
    UI\_BindKeyEvent(OKEY, "cheat\_o")  
    UI\_BindKeyEvent(LKEY, "cheat\_l")  
    Rule\_Add("icdeadpeople")  
    Universe\_EnableCmd(0, MUI\_ScuttleCommand)  
    SobGroup\_AbilityActivate("Player\_Ships0", AB\_Scuttle, 0)  
    SobGroup\_AbilityActivate("Player\_Ships0", AB\_Retire, 0)  
    SobGroup\_Create("shipsInVolume")  
    SobGroup\_Create("fightersInVolume")  
    SobGroup\_Create("tempSobGroup")  
    UI\_BindKeyEvent(ESCKEY, "skippingNIS")  
    SobGroup\_DockSobGroupInstant("Mothership", "Tanis")  
    SobGroup\_AllowPassiveActionsAlways("Mothership", 1)  
    Rule\_Add("Animate\_MothershipDoorOpen")  
    Rule\_Add("Animate\_MothershipDoorClose")  
    Sound\_SpeechSubtitlePath("speech:missions/m\_01/")  
    Player\_SetPlayerName(0, "Hiigaran Navy")  
    Player\_SetPlayerName(1, "")  
    Player\_SetPlayerName(2, "Tanis Defence Force")  
    Player\_SetPlayerName(3, "Vaygr Assault Force")  
    SetAlliance(0, 1)  
    SetAlliance(1, 0)  
    Player\_SetDefaultShipTactic(1, AggressiveTactics)  
    CPU\_Enable(1, 0)  
    CPU\_Enable(2, 0)  
    CPU\_Enable(3, 0)  
    DisableMothership()  
    FE\_TaskbarIgnoreProfilePhase(1)  
    g\_NISState = NISGetPlayingHandle("nis/NIS01A")  
    NISDisableInterface(1)  
    Rule\_Add("Rule\_NIS01AComplete")  
    Rule\_Remove("Rule\_Init")  
    Rule\_Add("Rule\_PlayerWins")  
    Rule\_Add("Rule\_PlayerLose")  
end  
  
function PostNISInit()  
    Player\_GrantResearchOption(3, "HyperspaceRecoveryTimeUpgradeSPGAME")  
    Player\_GrantResearchOption(3, "HyperspaceTransitionTimeUpgradeSPGAME")  
    HW2\_SetResearchLevel(1)  
end  
  
function Rule\_NIS01AComplete()  
    if  NISComplete(g\_NISState)==1 then  
        SobGroup\_SetMadState("Mothership", "Normal")  
        g\_NISState = 0  
        UI\_UnBindKeyEvent(ESCKEY)  
        Sound\_MusicPlayType("data:sound/music/ambient/AMB\_01", MUS\_Ambient)  
        Event\_Start("intelevent\_beginharvesting")  
        PostNISInit()  
        Rule\_Add("Rule\_OpeningIntelEventComplete")  
        Rule\_Remove("Rule\_NIS01AComplete")  
    end  
  
end  
  
function Rule\_OpeningIntelEventComplete()  
    if  Event\_IsDone("intelevent\_beginharvesting")==1 then  
        UI\_ClearEventScreen()  
        Camera\_SetLetterboxStateNoUI(0, 0)  
        Rule\_Add("Rule\_BuildSubsystems")  
        Rule\_Remove("Rule\_OpeningIntelEventComplete")  
        Rule\_Add("Rule\_PlaySaveGameLocationCard")  
        Rule\_AddInterval("Rule\_SaveTheGameMissionStart", 1)  
    end  
  
end  
  
function Rule\_SaveTheGameMissionStart()  
    Rule\_Remove("Rule\_SaveTheGameMissionStart")  
    g\_save\_id = (g\_save\_id + 1)  
    Campaign\_QuickSaveNb(g\_save\_id, "$6400")  
end  
  
function Rule\_BeginHarvesting()  
    if  Player\_GetRU(g\_playerID)\>=700 then  
        Objective\_SetState(obj\_prim\_beginharvesting\_id, OS\_Complete)  
        Rule\_Remove("Rule\_BeginHarvesting")  
    end  
  
end  
  
function Rule\_BuildSubsystems()  
    if  Player\_GetRU(g\_playerID)\>=700 then  
        Ping\_Remove(ping\_resource\_operation\_id)  
        Objective\_SetState(obj\_prim\_beginharvesting\_id, OS\_Complete)  
        Event\_Start("intelevent\_subsystemconstruction")  
        Rule\_Add("Rule\_HasBuiltFighterSubsystem")  
        Rule\_Remove("Rule\_BuildSubsystems")  
        Rule\_Add("Rule\_SaveAfterBuildFacility")  
    end  
  
end  
  
function Rule\_SaveAfterBuildFacility()  
    if  Event\_IsDone("intelevent\_subsystemconstruction")==1 then  
        Player\_UnrestrictBuildOption(g\_playerID, "Hgn\_MS\_Production\_Fighter")  
        UI\_AddToEventScreen("STATUS\_BuildAvaliable\_1")  
        Rule\_Remove("Rule\_SaveAfterBuildFacility")  
    end  
  
end  
  
function Rule\_HasBuiltFighterSubsystem()  
    if  Stats\_ShipsCreated(g\_playerID, GetShipId("Hgn\_MS\_Production\_Fighter")\>=1 then  
        SobGroup\_SetInvulnerabilityOfHardPoint("Mothership", "HardpointProduction1", 1)  
        Objective\_SetState(obj\_prim\_buildfightersubsystem\_id, OS\_Complete)  
        Rule\_Remove("Rule\_HasBuiltFighterSubsystem")  
        Event\_Start("intelevent\_constructinterceptors")  
        Rule\_Add("Rule\_HasBuiltInterceptors")  
        Rule\_Add("Rule\_PlayerHasBegunBuildingInterceptors")  
        Rule\_Add("Rule\_SaveAfterBuildFighters")  
    end  
  
end  
  
function Rule\_SaveAfterBuildFighters()  
    if  Event\_IsDone("intelevent\_constructinterceptors")==1 then  
        Rule\_Remove("Rule\_SaveAfterBuildFighters")  
    end  
  
end  
  
function Rule\_PlayerHasBegunBuildingInterceptors()  
    if  Player\_HasQueuedBuild(0, "Hgn\_Interceptor")==1 then  
        Rule\_AddInterval("Rule\_DeployDrones", 20)  
        Rule\_Remove("Rule\_PlayerHasBegunBuildingInterceptors")  
    end  
  
end  
  
function Rule\_DeployDrones()  
    SobGroup\_Create("AllTargetDrones")  
    DeployDrones()  
    Rule\_AddInterval("MoveDrones", 4)  
    Rule\_Remove("Rule\_DeployDrones")  
end  
  
function DeployDrones()  
    for i = 1,9,1 do  
        g\_drone\[i\] = SobGroup\_CreateShip("Station\_Chimera", "Hgn\_TargetDrone")  
        g\_probesdeployed = 1  
        SobGroup\_SobGroupAdd("AllTargetDrones", g\_drone\[i\])  
    end  
end  
  
function SwitchOwnerDrones()  
    if  g\_currentdronebeingswitched\>=9 then  
        Rule\_Remove("SwitchOwnerDrones")  
    end  
  
    SobGroup\_SwitchOwner(g\_drone\[g\_currentdronebeingswitched\], 2)  
    g\_currentdronebeingswitched = (g\_currentdronebeingswitched + 1)  
end  
  
function MoveDrones()  
    droneslaunched = 0  
    for i = 1,9,1 do  
        if  g\_dronemoved\[i\]\~=0 and SobGroup\_IsDockedSobGroup(g\_drone\[i\], "Station\_Chimera")==0 then  
            SobGroup\_Move(2, g\_drone\[i\], "vol\_TargetDrone\_"..i)  
            g\_dronemoved\[i\] = 1  
            droneslaunched = (droneslaunched + 1)  
        end  
  
    end  
    if  droneslaunched==9 then  
        Rule\_Remove("MoveDrones")  
    end  
  
end  
  
function Rule\_HasBuiltInterceptors()  
    if  Stats\_ShipsCreated(g\_playerID, GetShipId("Hgn\_Interceptor")\>=5 and droneslaunched==9 then  
        Objective\_SetState(obj\_prim\_buildtwointerceptors\_id, OS\_Complete)  
        Event\_Start("intelevent\_movetochimera")  
        Rule\_Remove("Rule\_HasBuiltInterceptors")  
        Rule\_Add("Rule\_MoveToChimeraCompleted")  
    end  
  
end  
  
function Rule\_MoveToChimeraCompleted()  
    if  Event\_IsDone("intelevent\_movetochimera")==1 then  
        Rule\_Add("Rule\_PlayerIsAtChimera")  
        Rule\_Remove("Rule\_MoveToChimeraCompleted")  
    end  
  
end  
  
function Rule\_ChimeraReporting()  
    Player\_FillShipsByType("tempSobGroup", 2, "Hgn\_TargetDrone")  
    if  g\_probesdeployed==1 and SobGroup\_Count("tempSobGroup")==3 then  
        Event\_Start("speechevent\_chimerareporting")  
        Rule\_Remove("Rule\_ChimeraReporting")  
    end  
  
end  
  
function Rule\_PlayerIsAtChimera()  
    Player\_FillShipsByType("tempSobGroup", 2, "Hgn\_TargetDrone")  
    if  g\_probesdeployed==1 and SobGroup\_Empty("tempSobGroup")==1 and Event\_IsDone("speechevent\_chimerareporting")==1 then  
        Objective\_SetState(obj\_prim\_movetochimera\_id, OS\_Complete)  
        Ping\_Remove(ping\_targetdrones\_id)  
        Rule\_AddInterval("Rule\_PlayNIS01B", 2)  
        Rule\_Remove("Rule\_PlayerIsAtChimera")  
    end  
  
end  
  
function Rule\_PlayNIS01B()  
    if  Event\_IsDone("speechevent\_attackcomplete")==1 and Event\_IsDone("speechevent\_chimerareporting")==1 then  
        SobGroup\_FillShipsByType("tempSobGroup", "Player\_Ships0", "Hgn\_Interceptor")  
        SobGroup\_MoveToSobGroup("tempSobGroup", "Station\_Chimera")  
        NISLoad("nis/NIS01B")  
        Sensors\_EnableCameraZoom(0)  
        Sensors\_Toggle(0)  
        Sensors\_EnableToggle(0)  
        g\_NISState = NISPlay("nis/NIS01B")  
        Rule\_Add("Rule\_NIS01B\_completed")  
        Rule\_Remove("Rule\_PlayNIS01B")  
        Sensors\_EnableCameraZoom(1)  
    end  
  
end  
  
function SpawnMoreVaygrBombers()  
    SobGroup\_FillShipsByType("tempSobGroup", "Player\_Ships0", "Hgn\_Interceptor")  
    numberOfInterceptors = SobGroup\_Count("tempSobGroup")  
    print("interceptors at chimera: "..numberOfInterceptors)  
    while  numberOfInterceptors\>=15 do  
        numberOfNewAttackBombers = numberOfInterceptors / 5  
        floor(numberOfNewAttackBombers)  
        numberOfNewAttackBombers = (numberOfNewAttackBombers + -2)  
        for i = 1,numberOfNewAttackBombers,1 do  
            SobGroup\_SpawnNewShipInSobGroup(3, "Vgr\_Bomber", "Vgr\_Bombers", "Vgr\_Bombers", "vol\_SpawnMoreBomberSquads")  
        end  
    end  
  
end  
  
function Rule\_NIS01B\_completed()  
    if  NISComplete(g\_NISState)==1 then  
        Sensors\_EnableToggle(1)  
        SobGroup\_Spawn("Vgr\_Bombers", "vol\_SpawnMoreBomberSquads\_1")  
        Sound\_MusicPlayType("data:sound/music/battle/battle\_01", MUS\_Battle)  
        SpawnMoreVaygrBombers()  
        Event\_Start("intelevent\_perimiterbreached")  
        SobGroup\_Attack(3, "Vgr\_Bombers", "Station\_Chimera")  
        SobGroup\_Create("ChimerasInterceptors")  
        SobGroup\_SpawnNewShipInSobGroup(0, "Hgn\_Interceptor", "ChimeraInterceptors", "ChimerasInterceptors", "vol\_ChimeraInterceptors")  
        SobGroup\_MoveToSobGroup("ChimerasInterceptors", "Vgr\_Bombers")  
        Rule\_AddInterval("Rule\_StopNewInterceptors", 1)  
        Rule\_Remove("Rule\_NIS01B\_completed")  
        Rule\_Add("Rule\_KeepChimeraAlive")  
        Rule\_Add("Rule\_DisableChimera")  
        Rule\_Add("Rule\_DamageChimera")  
        Rule\_Add("Rule\_ChimeraAttackersEliminated")  
        Rule\_Add("Rule\_PlaySaveGameLocationCard")  
        Rule\_AddInterval("Rule\_SaveTheGameVaygrAttack", 1)  
    end  
  
end  
  
function Rule\_SaveTheGameVaygrAttack()  
    Rule\_Remove("Rule\_SaveTheGameVaygrAttack")  
    g\_save\_id = (g\_save\_id + 1)  
    Campaign\_QuickSaveNb(g\_save\_id, "$6401")  
end  
  
function Rule\_StopNewInterceptors()  
    SobGroup\_Stop(0, "ChimerasInterceptors")  
    Rule\_Remove("Rule\_StopNewInterceptors")  
end  
  
function Rule\_KeepChimeraAlive()  
    if  SobGroup\_HealthPercentage("Station\_Chimera")\<=0.15 then  
        SobGroup\_SetHealth("Station\_Chimera", 0.1)  
        g\_chimeradisabled = 1  
    end  
  
end  
  
function Rule\_DamageChimera()  
    if  SobGroup\_HealthPercentage("Station\_Chimera")\<g\_healthofchimera then  
        if  SobGroup\_HealthPercentage("Station\_Chimera")\>=0.15 then  
            SobGroup\_TakeDamage("Station\_Chimera", 0.05)  
            SobGroup\_FillBattleScar("Station\_Chimera", "Plasma\_Bomb/Plasma\_Bomb")  
            g\_healthofchimera = SobGroup\_HealthPercentage("Station\_Chimera")  
        end  
  
    end  
  
end  
  
function Rule\_DisableChimera()  
    if  SobGroup\_HealthPercentage("Station\_Chimera")\<=0.5 then  
        SobGroup\_AbilityActivate("Station\_Chimera", AB\_Sensors, 0)  
        SobGroup\_AbilityActivate("Station\_Chimera", AB\_Steering, 0)  
        Rule\_Remove("Rule\_DisableChimera")  
    end  
  
end  
  
function Rule\_ChimeraAttackersEliminated()  
    if  SobGroup\_Empty("Vgr\_Bombers")==1 then  
        Objective\_SetState(obj\_prim\_defeatvaygratchimera\_id, OS\_Complete)  
        SobGroup\_AbilityActivate("Station\_Chimera", AB\_Sensors, 0)  
        SobGroup\_AbilityActivate("Station\_Chimera", AB\_Steering, 0)  
        Rule\_Add("Rule\_CreateMothershipAttackers")  
        Rule\_Add("Rule\_LaunchTheMothership")  
        Rule\_Remove("Rule\_DamageChimera")  
        Rule\_Remove("Rule\_KeepChimeraAlive")  
        Rule\_Remove("Rule\_ChimeraAttackersEliminated")  
    end  
  
end  
  
function Rule\_CreateMothershipAttackers()  
    SobGroup\_Create("MothershipAttackers")  
    SobGroup\_Create("MothershipAttackers\_Bombers\_1")  
    SobGroup\_Create("MothershipAttackers\_Bombers\_2")  
    SobGroup\_SpawnNewShipInSobGroup(3, "Vgr\_HeavyMissileFrigate", "MothershipAttackers0", "MothershipAttackers", "vol\_SpawnMothershipAttackers")  
    for i = 1,2,1 do  
        SobGroup\_SpawnNewShipInSobGroup(3, "Vgr\_Bomber", "MothershipAttackers\_B1"..i, "MothershipAttackers\_Bombers\_1", "vol\_SpawnMothershipAttackers")  
    end  
    for i = 1,2,1 do  
        SobGroup\_SpawnNewShipInSobGroup(3, "Vgr\_Bomber", "MothershipAttackers\_B2"..i, "MothershipAttackers\_Bombers\_2", "vol\_SpawnMothershipAttackers")  
    end  
    SobGroup\_Attack(3, "MothershipAttackers", "Mothership")  
    SobGroup\_Attack(3, "MothershipAttackers\_Bombers\_1", "Tanis\_Structure\_1")  
    SobGroup\_Attack(3, "MothershipAttackers\_Bombers\_2", "Tanis\_Structure\_2")  
    FOW\_RevealGroup("MothershipAttackers", 1)  
    Rule\_Remove("Rule\_CreateMothershipAttackers")  
end  
  
function Rule\_LaunchTheMothership()  
    SobGroup\_FillShipsByType("tempSobGroup", "Player\_Ships0", "Hgn\_Interceptor")  
    SobGroup\_ParadeSobGroup("tempSobGroup", "Mothership", 0)  
    Event\_Start("autofocus\_mothershiplaunches")  
    Rule\_Add("Rule\_MothershipHasLaunched")  
    Rule\_Remove("Rule\_LaunchTheMothership")  
end  
  
function Rule\_MothershipHasLaunched()  
    if  Event\_IsDone("autofocus\_mothershiplaunches")==1 then  
        Player\_UnrestrictBuildOption(g\_playerID, "Hgn\_AttackBomber")  
        Event\_Start("intelevent\_chimeraissafe")  
        Rule\_Add("Rule\_DeployGates")  
        Rule\_Add("Rule\_HasBuiltAttackBombers")  
        Rule\_Remove("Rule\_MothershipHasLaunched")  
        Rule\_Add("Rule\_KeepTanisAlive1")  
        Rule\_Add("Rule\_KeepTanisAlive2")  
    end  
  
end  
  
function Rule\_ChimeraIsSafeCompleted()  
    if  Event\_IsDone("intelevent\_chimeraissafe")==1 then  
        Rule\_Remove("Rule\_ChimeraIsSafeCompleted")  
        Rule\_Add("Rule\_PlaySaveGameLocationCard")  
        Rule\_AddInterval("Rule\_SaveTheGameProtectMothership", 1)  
    end  
  
end  
  
function Rule\_SaveTheGameProtectMothership()  
    Rule\_Remove("Rule\_SaveTheGameProtectMothership")  
    g\_save\_id = (g\_save\_id + 1)  
    Campaign\_QuickSaveNb(g\_save\_id, "$6402")  
end  
  
function Rule\_BuildAttackBombers()  
    if  Player\_HasResearch(g\_playerID, "PlasmaBombs")==1 then  
        Player\_SetRU(0, (Player\_GetRU(0) + 700))  
        Objective\_SetState(obj\_prim\_researchplasmabomb\_id, OS\_Complete)  
        Player\_UnrestrictBuildOption(g\_playerID, "Hgn\_AttackBomber")  
        Event\_Start("speechevent\_buildattackbombers")  
        Rule\_Add("Rule\_HasBuiltAttackBombers")  
        Rule\_Remove("Rule\_BuildAttackBombers")  
    end  
  
end  
  
function Rule\_HasBuiltAttackBombers()  
    if  Stats\_ShipsCreated(g\_playerID)\>=5 then  
        Objective\_SetState(obj\_prim\_buildtwobombers\_id, OS\_Complete)  
        Player\_UnrestrictBuildOption(0, "Hgn\_C\_Module\_Research")  
        Player\_UnrestrictBuildOption(0, "Hgn\_MS\_Module\_Research")  
        Player\_UnrestrictBuildOption(0, "Hgn\_Scout")  
        Player\_UnrestrictBuildOption(0, "Hgn\_ResourceCollector")  
        Player\_UnrestrictBuildOption(0, "Hgn\_Probe")  
        Rule\_Remove("Rule\_HasBuiltAttackBombers")  
        Rule\_AddInterval("Rule\_StartCheckingNoBombers", 5)  
    end  
  
end  
  
function Rule\_StartCheckingNoBombers()  
    Rule\_Add("Rule\_PlayerHasNoBombers")  
    Rule\_Remove("Rule\_StartCheckingNoBombers")  
end  
  
function Rule\_KeepTanisAlive1()  
    if  SobGroup\_HealthPercentage("Tanis\_Structure\_1")\<=0.15 then  
        SobGroup\_SetHealth("Tanis\_Structure\_1", 0.2)  
    end  
  
end  
  
function Rule\_KeepTanisAlive2()  
    if  SobGroup\_HealthPercentage("Tanis\_Structure\_2")\<=0.15 then  
        SobGroup\_SetHealth("Tanis\_Structure\_2", 0.2)  
    end  
  
end  
  
function Rule\_DeployGates()  
    for i = 1,3,1 do  
        SobGroup\_Move(3, "WaveOne\_Gate\_"..i.."b", "vol\_WaveOne\_Gate\_"..i.."\_B")  
        Rule\_Add("Rule\_WaveOne\_Gate"..i.."\_InPosition")  
    end  
    Rule\_Add("Rule\_BeginHyperspaceAtGate")  
    Rule\_Add("Rule\_AttackAtGate")  
    Rule\_Add("Rule\_GateDestroyed")  
    for i = 1,3,1 do  
        SobGroup\_Create("waveone\_tempgroup"..i)  
    end  
    Rule\_Add("Rule\_AllGatesDestroyed")  
    Rule\_Add("Rule\_FirstGatesDestroyed")  
    Rule\_Remove("Rule\_DeployGates")  
end  
  
function Rule\_WaveOne\_Gate1\_InPosition()  
    if  SobGroup\_FillSobGroupInVolume("shipsInVolume", "WaveOne\_Gate\_1b", "vol\_WaveOne\_Gate\_1\_B")==1 then  
        g\_gatedeployed = (g\_gatedeployed + 1)  
        SobGroup\_FormHyperspaceGate("WaveOne\_Gate\_1a", "WaveOne\_Gate\_1b")  
        Rule\_Remove("Rule\_WaveOne\_Gate1\_InPosition")  
    end  
  
end  
  
function Rule\_WaveOne\_Gate2\_InPosition()  
    if  SobGroup\_FillSobGroupInVolume("shipsInVolume", "WaveOne\_Gate\_2b", "vol\_WaveOne\_Gate\_2\_B")==1 then  
        g\_gatedeployed = (g\_gatedeployed + 1)  
        SobGroup\_FormHyperspaceGate("WaveOne\_Gate\_2a", "WaveOne\_Gate\_2b")  
        Rule\_Remove("Rule\_WaveOne\_Gate2\_InPosition")  
    end  
  
end  
  
function Rule\_WaveOne\_Gate3\_InPosition()  
    if  SobGroup\_FillSobGroupInVolume("shipsInVolume", "WaveOne\_Gate\_3b", "vol\_WaveOne\_Gate\_3\_B")==1 then  
        g\_gatedeployed = (g\_gatedeployed + 1)  
        SobGroup\_FormHyperspaceGate("WaveOne\_Gate\_3a", "WaveOne\_Gate\_3b")  
        Rule\_Remove("Rule\_WaveOne\_Gate3\_InPosition")  
    end  
  
end  
  
function Rule\_BeginHyperspaceAtGate()  
    for i = 1,getn(WaveOne\_GateAttackers),1 do  
        if  WaveOne\_GateAttackers\[i\]==0 and SobGroup\_IsGateDeployed("WaveOne\_Gate\_"..i.."a", "WaveOne\_Gate\_"..i.."b")==1 then  
            if  g\_createattackers==1 then  
                CreateMoreAttackers()  
                g\_createattackers = 0  
            end  
  
            SobGroup\_UseHyperspaceGate("WaveOne\_Attackers\_"..i, "WaveOne\_Gate\_"..i.."a")  
            WaveOne\_GateAttackers\[i\] = 1  
            g\_WaveOne\_HyperspaceIssued = (g\_WaveOne\_HyperspaceIssued + 1)  
            if  g\_WaveOne\_HyperspaceIssued\>=1 then  
                g\_gatejustopened = "WaveOne\_Gate\_"..i.."b"  
                Subtitle\_TimeCounterEnd()  
                Event\_Start("intelevent\_moreincoming")  
            end  
  
        end  
  
    end  
    if  g\_WaveOne\_HyperspaceIssued==getn(WaveOne\_GateAttackers) then  
        Rule\_Remove("Rule\_BeginHyperspaceAtGate")  
    end  
  
end  
  
function Rule\_AttackAtGate()  
    for i = 1,getn(WaveOne\_GateAttackers),1 do  
        if  WaveOne\_GateAttackers\[i\]==1 and SobGroup\_FillSobGroupInVolume("tempSobGroup", "WaveOne\_Attackers\_"..i, "vol\_WaveOne\_Gate\_"..i.."\_B")==1 then  
            if  i==1 then  
                SobGroup\_Attack(3, "WaveOne\_Attackers\_"..i, "Tanis\_Structure\_1")  
            elseif  i==2 then  
                SobGroup\_Attack(3, "WaveOne\_Attackers\_"..i, "Tanis\_Structure\_1")  
            elseif  i==3 then  
                SobGroup\_Attack(3, "WaveOne\_Attackers\_"..i, "Tanis\_Structure\_2")  
            end  
  
            WaveOne\_GateAttackers\[i\] = 2  
            g\_WaveOne\_AttacksIssued = (g\_WaveOne\_AttacksIssued + 1)  
            print("attack "..i.." issued")  
        end  
  
    end  
    if  g\_WaveOne\_AttacksIssued==getn(WaveOne\_GateAttackers) then  
        Rule\_Remove("Rule\_AttackAtGate")  
    end  
  
end  
  
function Rule\_GateDestroyed()  
    for i = 1,getn(WaveOne\_GateAttackers),1 do  
        if  SobGroup\_Empty("WaveOne\_Gate\_"..i.."b")==1 and WaveOne\_GateAttackers\[i\]\~=3 then  
            WaveOne\_GateAttackers\[i\] = 3  
            g\_WaveOne\_GatesDestroyed = (g\_WaveOne\_GatesDestroyed + 1)  
            print("gate "..i.." destroyed")  
            if  g\_WaveOne\_GatesDestroyed==3 then  
                Rule\_Remove("Rule\_PlayerHasNoBombers")  
                Rule\_Remove("Rule\_GateDestroyed")  
            end  
  
        end  
  
    end  
end  
  
function Rule\_AllGatesDestroyed()  
    if  g\_WaveOne\_GatesDestroyed==3 and SobGroup\_Empty("Vgr\_AllGateAttacks")==1 then  
        Objective\_SetState(obj\_prim\_destroyvaygrgates\_id, OS\_Complete)  
        SobGroup\_FillSobGroupInVolume("tempSobGroup", "Player\_Ships3", "vol\_GateStartPoint")  
        SobGroup\_TakeDamage("tempSobGroup", 1)  
        Rule\_Remove("Rule\_AllGatesDestroyed")  
        Rule\_Remove("Rule\_PlayerHasNoBombers")  
    end  
  
end  
  
function Rule\_FirstGatesDestroyed()  
    if  g\_WaveOne\_GatesDestroyed==1 then  
        Event\_Start("speechevent\_firstgatedestroyed")  
        Rule\_Remove("Rule\_FirstGatesDestroyed")  
    end  
  
end  
  
function CreateMoreAttackers()  
    SobGroup\_FillShipsByType("tempSobGroup", "Player\_Ships0", "Hgn\_Interceptor")  
    numberOfInterceptors = SobGroup\_Count("tempSobGroup")  
    SobGroup\_FillShipsByType("tempSobGroup", "Player\_Ships0", "Hgn\_AttackBomber")  
    numberOfBombers = SobGroup\_Count("tempSobGroup")  
    print("interceptors: "..numberOfInterceptors)  
    print("bombers: "..numberOfBombers)  
    if  numberOfInterceptors\>=15 then  
        numberOfNewAttackBombers = numberOfInterceptors / 5  
        numberOfNewAttackBombers = numberOfNewAttackBombers / 2  
        floor(numberOfNewAttackBombers)  
        while  numberOfNewAttackBombers\>0 do  
            print("creating new bombers: "..numberOfNewAttackBombers)  
            for i = 1,numberOfNewAttackBombers,1 do  
                SobGroup\_SpawnNewShipInSobGroup(3, "Vgr\_Bomber", "WaveOne\_Attackers\_A"..i, "WaveOne\_Attackers\_1", "vol\_WaveOne\_Gate\_1\_A")  
            end  
            for i = 1,numberOfNewAttackBombers,1 do  
                SobGroup\_SpawnNewShipInSobGroup(3, "Vgr\_Bomber", "WaveOne\_Attackers\_B"..i, "WaveOne\_Attackers\_3", "vol\_WaveOne\_Gate\_3\_A")  
            end  
        end  
  
        SobGroup\_SetTactics("WaveOne\_Attackers\_1", AggressiveTactics)  
        SobGroup\_SetTactics("WaveOne\_Attackers\_3", AggressiveTactics)  
        SobGroup\_SobGroupAdd("Vgr\_MothershipAttackers", "WaveOne\_Attackers\_1")  
        SobGroup\_SobGroupAdd("Vgr\_MothershipAttackers", "WaveOne\_Attackers\_3")  
    end  
  
    if  numberOfBombers\>=10 then  
        healthOfGates = numberOfBombers / 5  
        healthOfGates = healthOfGates / 2  
        for i = 1,3,1 do  
            SobGroup\_SetHealth("WaveOne\_Gate\_"..i.."a", healthOfGates)  
        end  
        numberOfNewInterceptors = numberOfBombers / 5  
        numberOfNewInterceptors = numberOfNewInterceptors / 2  
        floor(numberOfNewInterceptors)  
        while  numberOfNewInterceptors\>0 do  
            print("creating new interceptors: "..numberOfNewInterceptors)  
            for i = 1,numberOfNewInterceptors,1 do  
                SobGroup\_SpawnNewShipInSobGroup(3, "Vgr\_Interceptor", "WaveOne\_Attackers\_2", "WaveOne\_Attackers\_2", "vol\_WaveOne\_Gate\_2\_A")  
            end  
        end  
  
        SobGroup\_SetTactics("WaveOne\_Attackers\_2", AggressiveTactics)  
        SobGroup\_SobGroupAdd("Vgr\_MothershipAttackers", "WaveOne\_Attackers\_2")  
    end  
  
end  
  
function Rule\_NewVaygrAttackingPlayer()  
    for i = 1,3,1 do  
        Player\_FillSobGroupInVolume("shipsInVolume", 3, "vol\_WaveOne\_Gate\_"..i.."\_B")  
        SobGroup\_FillSubstract("fightersInVolume", "shipsInVolume", "WaveOne\_Gate\_"..i.."b")  
        if  SobGroup\_Empty("fightersInVolume")==0 then  
            SobGroup\_SobGroupAdd("Vgr\_AllGateAttacks", "fightersInVolume")  
        end  
  
    end  
end  
  
function Rule\_PlayerHasNoBombers()  
    if  Player\_GetNumberOfSquadronsOfTypeAwakeOrSleeping(0, "Hgn\_AttackBomber")==0 then  
        Player\_SetRU(0, (Player\_GetRU(0) + 700))  
        Event\_Start("speechevent\_attackbombersdestroyed")  
        Rule\_Remove("Rule\_PlayerHasNoBombers")  
    end  
  
end  
  
function Rule\_VaygrEliminated()  
    if  SobGroup\_Empty("Vgr\_MothershipAttackers")==1 then  
        Objective\_SetState(obj\_prim\_protectmothership\_id, OS\_Complete)  
        Rule\_Remove("Rule\_VaygrEliminated")  
    end  
  
end  
  
function Rule\_PlayerWins()  
    if  Objective\_GetState(obj\_prim\_beginharvesting\_id)==OS\_Complete then  
        if  Objective\_GetState(obj\_prim\_buildfightersubsystem\_id)==OS\_Complete then  
            if  Objective\_GetState(obj\_prim\_buildtwointerceptors\_id)==OS\_Complete then  
                if  Objective\_GetState(obj\_prim\_destroyvaygrgates\_id)==OS\_Complete then  
                    if  g\_eventisdone==1 then  
                        SobGroup\_SetInvulnerabilityOfHardPoint("Mothership", "HardpointProduction1", 0)  
                        SobGroup\_AbilityActivate("Mothership", AB\_Move, 1)  
                        Universe\_EnableCmd(1, MUI\_ScuttleCommand)  
                        Event\_Start("intelevent\_mothershipjumps")  
                        Rule\_Add("Rule\_VaygrEnterHyperspace")  
                        Rule\_Remove("Rule\_PlayerWins")  
                    end  
  
                end  
  
            end  
  
        end  
  
    end  
  
end  
  
function MothershipHasLaunchedFromTanis()  
    if  SobGroup\_IsDockedSobGroup("Mothership", "Tanis")==0 then  
        return true  
    end  
  
end  
  
function Rule\_VaygrEnterHyperspace()  
    if  g\_vaygrexithyperspace==1 then  
        Event\_Start("vaygrexithyperspace")  
        Rule\_Remove("Rule\_VaygrEnterHyperspace")  
    end  
  
end  
  
function Rule\_PlayerLose()  
    if  SobGroup\_Empty("Mothership")==1 then  
        Event\_Start("speechevent\_playerloses")  
        Rule\_Remove("Rule\_PlayerLose")  
    end  
  
end

 Comments \[[Hide comments/form](http://wiki.hw2.info/ReferenceSampleCampaignLUA?show_comments=0)\]

The file is truncated when it is displayed (too many lines?). If you want to pick it up, do it from the edit page.

\-- [SunTzu](SunTzu.html) (2006-09-08 12:07:58)

[Page History](http://wiki.hw2.info/ReferenceSampleCampaignLUA/history "Click to view recent edits to this page") :: [2006-10-06 05:04:04](http://wiki.hw2.info/ReferenceSampleCampaignLUA/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/ReferenceSampleCampaignLUA/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 1.5924 seconds
