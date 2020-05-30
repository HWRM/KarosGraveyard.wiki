Homeworld 2 : [RDNTools](RDNTools.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**RDN Tools**  
  
**Downloading the Tools**  
  

The RDN Tools are available for download upon registering with the [RDN](RDN.html).  
They are also mirrored at RelicNews [here](http://www.relicnews.com/files/homeworld2/modding/homeworld2_rdn.exe)![http://www.relicnews.com/files/homeworld2/modding/homeworld2\_rdn.exe](http://wiki.hw2.info/images/url.png), and [here](http://www.relicnews.com/files/homeworld2/modding/hw2_rdn_update.exe)![http://www.relicnews.com/files/homeworld2/modding/hw2\_rdn\_update.exe](http://wiki.hw2.info/images/url.png) (for the December 2003 update).

  
  
**What You'll Find Inside**  
  

**FX Tools Editor:**  

This tool allows for the creation of custom special effects that can be used for things like weapons, resourcing, and other animations.

  

**FX Tools Manual:**  

The scripts you will need to make game mods.  

**Source Models afnd Textures:**  

Example ships, subsystems, resources, and nebulas in original formats (Requires Maya 3.0 and Photoshop 5.5 or higher).

  

**Relic Plug-Ins for Maya 3.0:**  

The tools used by Relic to create objects and levels. (Requires Maya 3.0 or higher).  

**Relic Plug-Ins for Photoshop:**  

The tools and actions used by Relic in the creation of game textures (Requires Photoshop 5.5 or higher).

  

**Sample Game Mod – Resource Race:**  

A sample game mod in ".big" file format.

  

**Documentation:**  

All of the documents you will need to use these assets and make game mods. These docs are provided in both PDF and MS Word formats.  
Note: documentation for "archive.exe" can also be found [here](http://archives.hw2.info/utilities/archive/IC_Archive_Tool_Documentation.doc)![http://archives.hw2.info/utilities/archive/IC\_Archive\_Tool\_Documentation.doc](http://wiki.hw2.info/images/url.png).  
Note: a tutorial describing how to use "archive.exe" to build a ".big" file can be found [here](TutorialBigFileCreator.html).

  

**IMPORTANT NOTE\!:**  

The Homeworld 2 Toolkit REQUIRES a retail version of Homeworld 2 .

  
  
**Information Regarding the December 2003 Update**  
  

This RDN Homeworld 2 Toolkit update contains all of the tools and documentation that has been added since the original tools kit was released in October 2003. This zip file contains the following items:

  

**Scar Documentation:**  

Detailed information regarding Relic's scripting language, including definitions of Scar instructions.

  

**FX Examples:**  

Examples of effects used in Homeworld 2. For use with the FX Tool.

  

**[BigFile](BigFile.html) Examples:**  

Examples of the archived file format used by Homeworld 2.

  

**Archive Documentation:**  

Documentation pertaining to the archive creation process.

  

**[MadState](http://wiki.hw2.info/MadState/edit "Create this page") Document:**  

Documentation pertaining to procedurally animating objects in Homeworld 2.

  

**Modifiers and Abilities Document:**  

Documentation explaining how to use our modifier system.

  

**Missing ".dll" For the Command-Line Archive Tool:**  

A library necessary for the command-line archive tool to properly create Bigfiles.

  

**GUI Archive Tool:**  

A Windows-based archive tool for use in creating Bigfiles.

  

**Background Example:**  

One of the backgrounds from Homeworld 2 to serve as a tutorial for instruction in using the background tool.

  

**UI Scripts:**  

The UI scripts used in Homeworld 2.

  

**AI Scripts:**  

The AI scripts used in Homeworld 2.

  

**HW2 Maya Tools Source:**  

This RDN Homeworld 2 update contains the source code for our Maya plug-ins, for use by modders who would like to recompile these tools to work with other modeling/texturing packages.

  
  
**Installation Instructions**  
  

1.  Make sure the **HW2\_ROOT** environment variable is defined and points to the directory where [Homeworld2](Homeworld2.html) is installed (e.g. "C:\\Program Files\\Sierra\\[Homeworld2](Homeworld2.html)"). This is done \[in Windows XP\] by clicking on **Control Panel** \> **System** \> **Advanced** \> **Environment Variables** and adding **HW2\_ROOT** as a new **System Variable**.
2.  Copy the contents of the RDN package into the "[Homeworld2](Homeworld2.html)" directory, if you haven't already done so. You should find a "Tools", "Maya", and "Documents" directory in the "[Homeworld2](Homeworld2.html)" directory, afterwards.
3.  Follow the instructions found in "Documents\\HW2\_Maya\_Install\_Doc.doc".
4.  Follow the instructions found in "Documents\\HW2\_PhotoshopActionInstallation.doc".
5.  Unarchive the core files into the "Data" directory by executing the following in the **Windows Command Prompt**:

  

`> cd %HW2_ROOT%\Data > ..\tools\bin\archive -a Homeworld2.big -e %HW2_ROOT%\Data.`

  

Note: for further details regarding the setup and usage of the HW2\_ROOT environmental variable, see [this thread](http://forums.relicnews.com/showthread.php?s=&threadid=22850)![http://forums.relicnews.com/showthread.php?s=\&threadid=22850](http://wiki.hw2.info/images/url.png).

  
  
**Related Pages:**  

  - [RDN](RDN.html)
  - [Big File Creator Tutorial](TutorialBigFileCreator.html)
  - [RDN Tools are now available.](http://forums.relicnews.com/showthread.php?s=&threadid=20254)![http://forums.relicnews.com/showthread.php?s=\&threadid=20254](http://wiki.hw2.info/images/url.png)
  - [Updated HW2 tools and HW2 Maya plug-in source available for download.](http://forums.relicnews.com/showthread.php?s=&threadid=21680)![http://forums.relicnews.com/showthread.php?s=\&threadid=21680](http://wiki.hw2.info/images/url.png)
  - [Documentation for "archive.exe"](http://archives.hw2.info/utilities/archive/IC_Archive_Tool_Documentation.doc)![http://archives.hw2.info/utilities/archive/IC\_Archive\_Tool\_Documentation.doc](http://wiki.hw2.info/images/url.png)
  - [Download Mirror](http://www.relicnews.com/files/homeworld2/modding/homeworld2_rdn.exe)![http://www.relicnews.com/files/homeworld2/modding/homeworld2\_rdn.exe](http://wiki.hw2.info/images/url.png)
  - [Download Mirror (for the December 2003 update)](http://www.relicnews.com/files/homeworld2/modding/hw2_rdn_update.exe)![http://www.relicnews.com/files/homeworld2/modding/hw2\_rdn\_update.exe](http://wiki.hw2.info/images/url.png)
  - [How to Add the HW2 Root Parameter to Windows 9X](http://forums.relicnews.com/showthread.php?s=&threadid=22850)![http://forums.relicnews.com/showthread.php?s=\&threadid=22850](http://wiki.hw2.info/images/url.png)
  - [RDN Lua scripts - versions](http://forums.relicnews.com/showthread.php?t=90181)![http://forums.relicnews.com/showthread.php?t=90181](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/RDNTools?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/RDNTools/history "Click to view recent edits to this page") :: [2006-04-21 23:38:08](http://wiki.hw2.info/RDNTools/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/RDNTools/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0931 seconds
