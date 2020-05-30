Homeworld 2 : [DocumentationAIFREncoder](DocumentationAIFREncoder.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**AIFR Encoder Documentation** from a post made to [RelicNews](RelicNews.html) by TheMamboMan. [Discussion](http://forums.relicnews.com/archive/index.php/t-1032.html)![http://forums.relicnews.com/archive/index.php/t-1032.html](http://wiki.hw2.info/images/url.png)  
  
The AIFR encoder is the one that Relic put out. I guess that they didn't need to worry about optimization during development. Some things can take a long time.  
  
I've found that this depends on the size of the input file and also the fidelity of the wav. If you have a wav that is stereo, 16bit and 44khz, and try to encode it lower than 768, then it'll take a long time and probably won't sound very good. If you are just doing sound effects, open the wavs with the sound recorder that comes with Windows. Then resave as mono, 22khz, 8bit. Not only will the drop the file size, but the results after encoder (at 384 or 512) will sound closer to the original. The encoder tries to keep too much sound detail in it when taking a stereo, 44khz, 16bit sound and encoding it to a low bitrate. The only really important gun sounds, for instance, would be the ION cannon and maybe the heavy plasma gun sound. The smaller guns like the smallenergycannon and particle gun sound is better kept at low quality and lowbitrate since you will have more of these sounds than something like an ION cannon.  
  
Also, for music, I wouldn't recommend going below 1024 bitrate if you care at all about the music. Yes, higher bitrates with tons of sounds could cause the game to slow a little, but 500 mhz should be able to keep up.  
For most others who have 1ghz or better, just go all out with music bitrate and user nothing less than 512 for sounds.  
  
Another note about sound effects:  

  - The length of the sound seems important. The AIFR encoder won't make a correct output file if the input wav is less than 1 second in playtime length.
  - Also, the Star Trek MOD guys found out that some sounds (especially the ION cannon) need to be several seconds in length, or pausing while one of these sounds is playing will crash the game.

These are corner cases that we wouldn't have to deal with if the source for HW goes open source (hopefully\!)  
The underwater sound can either be an incorrect header or just too low of a bitrate. Delphy's AIFR editor allows direct manipulation of the codecbitrate if you want to try to.  
  
**Discussion:**  

[Mamboman\!](http://forums.relicnews.com/archive/index.php/t-1032.html)![http://forums.relicnews.com/archive/index.php/t-1032.html](http://wiki.hw2.info/images/url.png)

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/DocumentationAIFREncoder?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/DocumentationAIFREncoder/history "Click to view recent edits to this page") :: [2006-04-23 22:34:14](http://wiki.hw2.info/DocumentationAIFREncoder/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/DocumentationAIFREncoder/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0783 seconds
