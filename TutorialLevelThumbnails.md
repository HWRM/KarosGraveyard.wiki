Homeworld 2 : [TutorialLevelThumbnails](TutorialLevelThumbnails.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Create MP Level Thumbnails** by �berJumper. [Discussion](http://forums.relicnews.com/showthread.php?s=&threadid=23057)![http://forums.relicnews.com/showthread.php?s=\&threadid=23057](http://wiki.hw2.info/images/url.png)  
  
The following tutorial explains how to create image thumbnails for your level files using Photoshop Elements (much cheaper than Real Photoshop). I've done this tutorial because none of the image software I have appears to save TGA files correctly for use as level thumbnails. I'll be looking into trying to get TGA files to work with Photoshop Elements as well (can't use it to create badges either).  
Note: This is the method I had to use to do this, and the resulting dds and rot files are substantially smaller than the new TGA file method used in the HW Classic Game Rules modification.  
  
If anyone's got any official Relic methods for creating these ROT files, that'd be awesome. I couldn't find anything in the documentation for the RDN tools about them.  
  
  
**Required Software:**  

  - Relic [RDN tools](RDNTools.html) (specifically the DDS Plugin)
  - [Spooky's ROT Tool](http://forums.relicnews.com/showthread.php?s=&threadid=20162)![http://forums.relicnews.com/showthread.php?s=\&threadid=20162](http://wiki.hw2.info/images/url.png)
  - [Photoshop Elements](http://www.adobe.com/products/tryadobe/download.jsp?ftpID=1915)![http://www.adobe.com/products/tryadobe/download.jsp?ftpID=1915](http://wiki.hw2.info/images/url.png) (comes with some Wacom Tablets)
  - The "[defaultmapthumbnail.DDS](http://www.relicnews.com/images/homeworld2/modding/defaultmapthumbnail.DDS)![http://www.relicnews.com/images/homeworld2/modding/defaultmapthumbnail.DDS](http://wiki.hw2.info/images/url.png)" file (can also be extracted from the "homeworld2.big" file)

  
**Prep Work:**  

  - Install Relic DDS plugin (which is actually an nvidia one) from "C:\\Program Files\\Relic Developer's Network\\tools\\Photoshop\\Plug-Ins\\File Formats" and move it to the "C:\\Program Files\\Adobe\\Photoshop Elements\\Plug-Ins\\File Formats" directory.
  - Take a screenshot (or any image you want really) to represent the level's thumbnail image.

  
**DDS File Creations:**  

  - Open the Screenshot you want to use as a thumb for your level
  - Open in Photoshop
  - Click **Image** \> **Resize...** to 365 wide 265 (you can resize your screenshot to 365 and just constrain proportions). Note: I think this may actually be 360 by 270, but am not sure. -Mikail
  - Click **Select** \> **All**
  - Click **Image** \> **Rotate** \> **Flip Vertically** Note: your image will be mirrored when you are creating the DDS file, when shown in game, it's right way up.  
  - Click **Edit** \> **Copy**
  - Click **File** \> **Open** to open the "defaultmapthumbnail.dds" file.
  - Click **Edit** \> **Paste**, and use the **Move** tool to move the thumbnail overtop of the original picture.
  - Click **File** \> **Save As...**
  - Select **DDS** from the file type box.
  - Name the file the same as your ".level" name + "\_thumb" (ex: "2p\_foundry.level" needs a file called "2p\_foundry\_thumb.dds")
  - When prompted for the options on the DDS file, select **DTX1 - 1 Bit Alpha** (this works)
  - Click **Save**  
    Note: if you don't have Photoshop, then you could also create a 32-bit .TGA image and convert it using the .DDS converter, found [here](http://www.levels4you.com/review.l4y?file=11236)![http://www.levels4you.com/review.l4y?file=11236](http://wiki.hw2.info/images/url.png). -Mikail

  
**ROT file Creation:**  

  - Open Spooky's "ROTTool.exe"
  - Click **File** \> **Create From File**
  - Select the DDS file you want to turn into a ROT file.
  - Click **Open**. The ROT file will automatically be created.
  - Find the ROT file, and rename it to remove the "\_NEW" part so you're left with "\<[LevelName](http://wiki.hw2.info/LevelName/edit "Create this page")\>\_thumb.ROT", where **\<[LevelName](http://wiki.hw2.info/LevelName/edit "Create this page")\>** is the name of your level.
  - Place the ROT file in the same directory as the ".level" file.

  
**Viewing the Thumbnail (Confirming it works):**  

  - Open Homeworld 2
  - Start a Player vs CPU game.
  - Select your map.
  - The thumbnail should show\!  
    Note: .ROT files will not transfer over Gamespy like .level files do. In order to view the thumbnails, players will have to download and install them separately.

  
**Related Pages:**  

[Tutorials](Tutorials.html)

[How to Make Maps for Homeworld 2](MappingTutorial.html)

[How to Create Custom Badges](TutorialBadges.html)

There are 3 comments on this page. \[[Display comments](http://wiki.hw2.info/TutorialLevelThumbnails?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialLevelThumbnails/history "Click to view recent edits to this page") :: [2005-10-08 10:07:12](http://wiki.hw2.info/TutorialLevelThumbnails/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialLevelThumbnails/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0898 seconds
