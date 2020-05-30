Homeworld 2 : [TutorialImportSound](TutorialImportSound.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**How to Import Sound Into Homeworld 2** by Slamoid  
  

1.  Download [Audacity](http://audacity.sourceforge.net/)![http://audacity.sourceforge.net/](http://wiki.hw2.info/images/url.png), a free sound-editing utility, and install it. Then use it to convert your sound file to a standard ".wav" file.
2.  Download the [AIFR Encoder](http://www.kgcooper.com/jg/resources/aifr_encoder.zip)![http://www.kgcooper.com/jg/resources/aifr\_encoder.zip](http://wiki.hw2.info/images/url.png) and put it in a folder. You'll have to do some thinking for yourself from here on.
3.  Use the above program on the ".wav" file, with a 512 setting.
4.  Download the [Relic Sound Tools](http://www.kgcooper.com/jg/resources/rlc_sound_tools.exe)![http://www.kgcooper.com/jg/resources/rlc\_sound\_tools.exe](http://wiki.hw2.info/images/url.png) and open the ".aifr" file that resulted from the last step with this. Change to the proper settings and save. \[Make sure and read the [AIFR Encoder Documentation](DocumentationAIFREncoder.html). It gives some explanantion as to what the proper settings should be. - Mikail\]
5.  Copy to the proper directory, rename to ".fda", and change scripts \[see next section\] if necessary\!

  
Rock on.  
  
**Changing the Sound Scripts** by Age2uN.  
  
You need to have the ".fda" file with your music in it. Lets assume its name is "MY.fda".  
In your "homeworld2\\data" directory create the path "Sound\\Music\\Mine". Put your "MY.fda" file there.  
Create a file with the same name as your ".fda", but with the suffix ".lua" (e.g. "MY.lua") in the same directory and fill it with these commands with your editor (notepad.exe o.e.):  
  

`version = 4 volume = 0.70000 randSampContainer = 0`

  
Save it.  
  
**Importing HW & Cata sounds/music into HW2** by Mikail  
  

1.  First, extract the ".bnk", ".vce", or ".wxd" files using [Penesound](http://www.a-fluffy.demon.co.uk/homeworld/utilities/penesound.zip)![http://www.a-fluffy.demon.co.uk/homeworld/utilities/penesound.zip](http://wiki.hw2.info/images/url.png).
2.  Write down the bitrate that Penesound reports for each ".aifr" file.
3.  Install the [AIF Plugin](http://www.3ddownloads.com/relicnews/aifr/In_Aif.dll)![http://www.3ddownloads.com/relicnews/aifr/In\_Aif.dll](http://wiki.hw2.info/images/url.png) into the [Winamp](http://www.winamp.com/)![http://www.winamp.com](http://wiki.hw2.info/images/url.png) (preferably version 2.91) plugins directory. In the Winamp preferences menu, select **Nullsoft Discwriter** as the output plugin.
4.  Play each ".aifr" file in Winamp. You won't hear anything, but a number of ".wav" files will have then been created.
5.  Next, convert the ".wav" files back into ".aifr" files using the [AIFR Encoder](http://www.3ddownloads.com/relicnews/aifr/AIFR_encoder.zip)![http://www.3ddownloads.com/relicnews/aifr/AIFR\_encoder.zip](http://wiki.hw2.info/images/url.png). The commandline should look something like this:  
    `enc.exe 001_1_aifr.wav 1.aifr 512`  
    The number at the end (e.g. 512) should correspond to the bitrate that Penesound reports for each file.  
6.  Change each file's extension from ".aifr" to ".fda".
7.  Create a ".lua" script with the same name of each ".fda" file.
8.  Place each pair of ".fda" and ".lua" files into one of the following directories, depending on the type of sound you're adding: "\\Data\\Sound\\", "\\Data\\Speech\\" or "\\Data\\Sfx\\".

  
**Related Pages:**  

[Tutorials](Tutorials.html)

[SOUND IMPORT HACKED\!\!\! Step-by-step info inside](http://forums.relicnews.com/showthread.php?s=&postid=295798#post295798)![http://forums.relicnews.com/showthread.php?s=\&postid=295798\#post295798](http://wiki.hw2.info/images/url.png)

[AIFR Encoder Documentation](DocumentationAIFREncoder.html)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/TutorialImportSound?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/TutorialImportSound/history "Click to view recent edits to this page") :: [2006-04-21 23:35:19](http://wiki.hw2.info/TutorialImportSound/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/TutorialImportSound/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0909 seconds
