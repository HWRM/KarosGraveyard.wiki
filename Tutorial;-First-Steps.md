[Original by Fear](https://www.balcora-gate.com/#/guide/fear-modding)

Also see a [video version](https://www.youtube.com/watch?v=i4GoCwTalxw) of the same topic.

Getting into modding can be pretty daunting. Many guides are out of date, or use outdated tools. This is a very terse step-by-step which will work with HWRM v2.1 on Windows 10/11 with Gearbox-only tooling.

### Homeworld Remastered Toolkit
Go to `Steam -> Library -> Tools` and install the Homeworld Remastered Toolkit. This package includes all the tooling necessary to begin modding, as well as some extra stuff.

The tools will be installed to `C:\Program Files (x86)\Steam\steamapps\common\Homeworld\GBXTools\`.

### Extract Data
Within the `\GBXTools\WorkshopTool\` directory exists `Archive.exe`. This is a command-line tool which can do various things with the compressed data files that store HWRM's moddable data.
1. Open any Command Line Interface (CLI) on your machine (such as the Command Prompt), and cd into `Archive.exe`'s location: 
```bash
cd "C:\Program Files (x86)\Steam\steamapps\common\Homeworld\GBXTools\WorkshopTool"
```
2. The files we're after are the `xxx.big` files located in `C:\Program Files (x86)\Steam\steamapps\common\Homeworld\HomeworldRM\Data`. I prefer to copy these into `Archive.exe`'s directory as it makes the commands much simpler. You can play around with it as you get more comfortable though. When modding, you only need to keep the files you actually want to change - do not bother to include any files you aren't modifying. That means if you want to make changes to a HW2 ship, you're *only* going to be interested in `HW2Ships.big`. I'll go forwards with this as an example.
3. Extract the contents of the big into a folder:
```bash
Archive.exe -a {{bigfile}} -e {{folderpath}}
```
Example:
```bash
Archive.exe -a HW2Ships.big -e my_mod
```
Repeat this step as necessary to add more data to your mod folder.

4. At this point we should delete any files we're not interested in modifying. If I only cared about making ion frigates twice as fast, I could delete every other file except `my_mod\ship\hgn_ioncannonfrigate\hgn_ioncannonfrigate.ship` as this is the file I'll need to change.

### Start Modding
Let's continue from the example above, and say I want to modify the Hiigaran ion cannon to fly twice as fast. I've already removed all the other files so my mod is essentially only comprised of `my_mod\ship\hgn_ioncannonfrigate\hgn_ioncannonfrigate.ship`.

Before we can start, we'll also need to add an empty file called `keeper.txt` to the root directory of our mod like so: `my_mod\keeper.txt`. This file allows the game to identify where to index data from.

1. Open up `hgn_ioncannonfrigate.ship` in your favourite editor (I recommend [VS Code](https://code.visualstudio.com/), or at least [Notepad++](https://notepad-plus-plus.org/))
2. Modify these lines:
```lua
NewShipType.thrusterMaxSpeed=165
NewShipType.mainEngineMaxSpeed=165
```
to:
```lua
NewShipType.thrusterMaxSpeed=330
NewShipType.mainEngineMaxSpeed=330
```
FYI: The difference between `thruster` and `main`, is that `truster` is the *strafing* speed of the ship, whereas `main` is the *forwards* speed of the ship! Since these values were identical before, let's keep them that way.  

3. Save the file. **This is a working mod!** Now we have to run it.

### Test Your Mod
To run a mod locally in HWRM without needed to publish it for the public, we can use launch options. To do this:
1. Go to your `Steam -> Library` and right click on HWRM `Properties` -> `Set Launch Options...`
2. Add the following:
```
 -moddatapath GBXTools\WorkshopTool\my_mod
```
You can move your mod around, but keep in mind the game begins its search from the root directory `Homeworld` folder.

3. **Launch the game to see your changes!**

When you're happy with your mod and want others to be able to subscribe to it on Workshop so they can play it too, you'll need to publish it. See the [Workshop Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=398897438&tscn=1483049527) to do so.

### Further Reading / resources

This was a quickstart guide to modding. In reality, to bring something to life, you'll need to be ready to spend quite a bit of time learning how modding for this game works. Depending on the feature, you might need to change a few lines, or hundreds - it's also possible that what you want is impossible!

[Karos](https://github.com/HWRM/KarosGraveyard/wiki) is an **invaluable** resource, containing many tutorials and importantly documentation on available functions. Make sure to utilise the search function:

![image](https://user-images.githubusercontent.com/17747768/158846128-fab34b92-fdfd-4915-9df8-e1b641f9fb42.png)

Don't forget you can decompile other people's mods using `Archive.exe` to see how they work.

With that said, it's dangerous to go alone, take these:
- [Tutorials](Tutorial-Reference)
- [Lua 4 Manual](https://www.lua.org/manual/4.0/manual.html) (HWRM use Lua 4)
- [Homeworld Discord](https://discord.gg/homeworld) Check out the `#hwrm-modding` channel to chat about modding.
- [Gearbox Forums: Homeworld Modding](https://forums.gearboxsoftware.com/c/homeworld/homeworld-modding/122) forum to discuss modding homeworld.

Finally, good luck!

