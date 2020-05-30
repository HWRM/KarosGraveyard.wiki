Homeworld 2 : [VariableSound](VariableSound.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

Found in "\*.lua" files in "data\\sound\\" and its subdirectories.  
See [this thread](http://forums.relicnews.com/showthread.php?t=94756)![http://forums.relicnews.com/showthread.php?t=94756](http://wiki.hw2.info/images/url.png) for additional info on sound file formats and bit counting.  
  

-----

  
version seems to always be 4  
priority possibly sets play priority when too many sounds are being played at once so the sound card can fill its channels  
compression number of unkown type  
volume number zero or greater that scales the volume of the source sound  
volumeRand a number to very the sound volume by  
frequency must be set to the frequency of the file otherwise it will speed up or slow down the playback  
frequencyRand provides a randomization range to make the sound vary a bit  
destination number of unkown type  
patch number of unkown type  
numChannels integer  
maxPolyphony this seems to mean how many of the instances of the sound can play at once, works best at low values  
loopStart the bit sample number to start the loop at  
loopEnd the bit sample number to end the loop at  
startOffset number of unkown type  
loopCount integer  
loopCountRand number of unkown type  
type3D number of unkown type  
doppler attempts a doppler effect has issues with camera rotations and is not recommended for ships (only non selectable objects)  
coneMin number of unkown type  
coneMax number of unkown type  
randSampContainer tells the sound shader to look for files in the directory with its same filename sequentially numbered, otherwise it looks for a file of the same name  
  
envelope table  

\[  

distance value at which the envelope points are set and the distance of the camera from the object that the sound is played  
volume volume setting at this distance (interpolated)  
reverb allows for a reverb effect (and how much)(interpolated) used for echos  
duration allows the sound play duration to be lengthend or shortened  
equalizer table  

\[1\] these values are essentially a tap filter that controls what frequencies are present at this point, numbers to the left are lower frequency and to the right are higher, this allows bass rumbles for distant sfx  
\[2\] number of unknown type  
\[3\] number of unknown type  
\[4\] number of unknown type  
\[5\] number of unknown type  
\[6\] number of unknown type  
\[7\] number of unknown type  
\[8\] number of unknown type  

\]

There are no comments on this page. \[[Add comment](http://wiki.hw2.info/VariableSound?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/VariableSound/history "Click to view recent edits to this page") :: [2007-09-03 23:05:52](http://wiki.hw2.info/VariableSound/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/VariableSound/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [MiKail](MiKail.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.0800 seconds
