Getting into modding can be pretty daunting. Many guides are out of date, or use outdated tools. This is a very terse step-by-step which will work with the latest versions of HWRM on modern Windows machines with Gearbox-only tooling. --Fear

### 1. Install the Homeworld Remastered Toolkit
You can find this in `Steam -> Library -> Tools`. This package includes all the tooling necessary to begin modding, as well as some extra stuff.

The tools will be installed to `C:\Program Files (x86)\Steam\steamapps\common\Homeworld\GBXTools\`.

### 2. Extract data using `Archive.exe`
`Archive.exe` is a command-line tool which can do various things with the compressed data files which store HWRM's moddable data. It lives in the `\GBXTools\WorkshopTool\` directory.
1. Open any CLI on your machine (such as cmd), and cd into `Archive.exe`'s location: 
```bash
cd C:\Program Files (x86)\Steam\steamapps\common\Homeworld\GBXTools\WorkshopTool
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
  1. Repeat this step as necessary to add more data to your mod folder.
4. At this point we should delete any files we're not interested in modifying. If I only cared about making ion frigates twice as fast, I could delete every other file except `my_mod\ship\hgn_ioncannonfrigate\hgn_ioncannonfrigate.ship` as this is the file I'll need to change.

### 3. Start modding
Let's continue from the examples in step 2, and say I want to modify the Hiigaran ion cannon to fly twice as fast. I've already removed all the other files so my mod is essentially only comprised of `ship\hgn_ioncannonfrigate\hgn_ioncannonfrigate.ship`:
```plaintext
my_mod\
|- ship\
|  |- hgn_ioncannonfrigate\
|  |  |- hgn_ioncannonfrigate.ship
```
Before we can start, we'll also need to add an empty file called `keeper.txt` to the root directory of our mod. This file allows the game to identify where to index data from:
```plaintext
my_mod\
|- keeper.txt
|- ship\
|  |- hgn_ioncannonfrigate\
|  |  |- hgn_ioncannonfrigate.ship
```
1. Open up `hgn_ioncannonfrigate.ship` in your favourite editor (I recommend [VSCode](https://code.visualstudio.com/), or at least [Notepad++](https://notepad-plus-plus.org/))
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

### 4. Test your mod
To run a mod locally in HWRM without needed to publish it for the public, we can use launch options. To do this:
1. Head into Steam
2. Find HWRM in your library
3. Right click -> `Properties` -> `Set Launch Options...`
4. Add the following:
```
 -moddatapath GBXTools\WorkshopTool\my_mod
```
You can move your mod around, but keep in mind the game begins its search from the root directory `Homeworld`.
5. **Launch the game to see your changes!**

When you're happy with your mod and want others to be able to subscribe to it on Workshop so they can play it too, you'll need to publish it. I'll cover that in a future guide.

### 5. Further reading / resources

This was a quickstart guide to modding. In reality, to bring something to life, you'll need to be ready to spend quite a bit of time learning how modding for this game works. Depending on the feature, you might need to change a few lines, or hundreds - it's also possible that what you want is impossible!

Don't forget you can decompile other people's mods using `Archive.exe` to see how they work.

With that said, it's dangerous to go alone, take these:
- [Lua 4 Manual](https://www.lua.org/manual/4.0/manual.html) (HWRM and HW2 use Lua 4)
- Check out the `#hwrm-modding` channel in the [Universe Discord channel](https://discord.gg/homeworld)
  - When there, check the pins - included are files documenting all the available functions for modding (`KarosGraveyard` is the most complete of these)
- [The modding master thread](https://forums.gearboxsoftware.com/t/modding-tutorials-master-thread/694826) on Gearbox forums. Quite a few links are out of date or incomplete, but take what you can get.

Finally, good luck!