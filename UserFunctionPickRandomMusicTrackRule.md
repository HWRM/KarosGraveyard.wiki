Homeworld 2 : [UserFunctionPickRandomMusicTrackRule](UserFunctionPickRandomMusicTrackRule.html)

**[Function Reference](FunctionReference.html)** :: [Scope Reference](ScopeReference.html) :: [Variable Reference](VariableReference.html)

**PickRandomMusicTrackRule()**  
  
**Description**  

Randomly selects a track from a playlist (in progress).

  
**Example**  

`Rule_Add("PickRandomMusicTrackRule")`

  
**Arguments**  

None.

  
**Instructions**  

Must be placed in a gamerules file.  
To change to custom music, update the playlist table file names and update the **lengthTable** with the track lengths in seconds. Also, you can optionally have a plain text track name \[to do...\].

  

Place battle track .fda's into the directory "data/sound/music/\<your music collection name\>/battle/".  
Place ambient track .fda's into the directory "data/sound/music/\<your music collection name\>/ambient/".

  
**Settings**  

**ambientIDX**: the starting index for the ambient tracks.  
**battleIDX**: the starting index for the battle tracks.  
**score\_flag**: if this is a multitrack playlist.  
**track\_count**: the number of tracks in the playlist.  
**music\_path**: the path to the music files in the HW2 directory.  
**musicTable**:  

**path**: the filename of the .fda file.  
**length**: the track length in seconds.  
**name**: plain text name (example: "adagio for strings").

  
**To do**  

  - add support for mp3s (maybe)
  - add support for options
  - add support for selecting specific track
  - add play controls

  
**Playlist Declaration (place this in a file data:scripts/scar/playlist.lua or similar and update the entry in the function declaration**  

ambientIDX=0  
battleIDX=2  
score\_flag=1  
track\_count= 4  
music\_path = "Data:sound/music/musicpath/"  
musicTable =  
{  
    {path="ambient01", length=181, name="track 01 name"},  
    {path="ambient02", length=209, name="track 02 name"},  
    {path="battle01", length=254, name="track 03 name"},  
    {path="battle02", length=159, name="track 04 name"},  
    {path="", length=0, name=""},   
} 

  

you can have multiple playlists and select them by changing the dofilepath("data:scripts/scar/playlist.lua") to point to a different playlist

  

place this in your gamerules or level file (prefereably gamerules)

  
**function declaration**  
  

\--=============================================================================  
function PickRandomMusicTrackRule()  
    local randNum = 0  
    local musicDir = ""  
    mode = 0  
    dofilepath("data:scripts/scar/playlist.lua")  
    if(score\_flag) then  
        if (mode == 0) then  
            tracks=track\_count  
            randNum = random(tracks)  
            if (randNum \< battleIDX) then  
                musicDir = "ambient/"  
            else  
                musicDir = "battle/"  
            end  
        elseif (mode == 1) then  
            tracks=battleIDX  
            randNum = random(tracks)  
            musicDir = "ambient/"  
        elseif (mode == 2) then  
            tracks=battleIDX-track\_count  
            randNum = random(tracks)  
            musicDir = "battle/"  
        end  
         
        local track\_length = musicTable\[randNum\].length  
        local track\_path = musicTable\[randNum\].path  
        local track\_name = musicTable\[randNum\].name  
        Sound\_MusicPlay(music\_path .. musicDir .. track\_path)  
        print(\[\[Level music (\]\] .. randNum .. \[\[): "\]\] .. track\_name .. \[\["\]\])  
        Rule\_AddInterval("PickRandomMusicTrackRule", track\_length)  
        Rule\_Remove("PickRandomMusicTrackRule")  
    else  
        local track\_length = musicTable\[1\].length  
        local track\_path = musicTable\[1\].path  
        local track\_name = musicTable\[1\].name  
        Sound\_MusicPlay(music\_path .. musicDir .. track\_path)  
    end  
end

  
**Authors**  

  - [EvilleJedi](EvilleJedi.html)
  - Mikail

  
**Related Pages:**  

[User-Created Functions](UserFunctionReference.html)

There are 2 comments on this page. \[[Display comments](http://wiki.hw2.info/UserFunctionPickRandomMusicTrackRule?show_comments=1#comments)\]

[Page History](http://wiki.hw2.info/UserFunctionPickRandomMusicTrackRule/history "Click to view recent edits to this page") :: [2006-09-01 13:20:40](http://wiki.hw2.info/UserFunctionPickRandomMusicTrackRule/revisions "Click to view recent revisions list for this page") [![XML](http://wiki.hw2.info/images/xml.png)](http://wiki.hw2.info/UserFunctionPickRandomMusicTrackRule/revisions.xml "Click to view recent page revisions in XML format.") :: Owner: [EvilleJedi](EvilleJedi.html) :: Search:

[Valid XHTML 1.0 Transitional](http://validator.w3.org/check/referer)![http://validator.w3.org/check/referer](http://wiki.hw2.info/images/url.png) :: [Valid CSS](http://jigsaw.w3.org/css-validator/check/referer)![http://jigsaw.w3.org/css-validator/check/referer](http://wiki.hw2.info/images/url.png) :: Powered by [Wikka Wakka Wiki 1.1.6.1](http://wikka.jsnx.com/)![http://wikka.jsnx.com/](http://wiki.hw2.info/images/url.png)

Page was generated in 0.2010 seconds
