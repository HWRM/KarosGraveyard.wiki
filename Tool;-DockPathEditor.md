**Documentation for the Text-Based Hardpoint/Dockpath/Marker Editor**  
  
#### Description
The Text-Based Hardpoint/Dockpath/Marker Editor, by pipakin, is used to extract/insert harpoints, MRKR chunks, and dock, launch and latch paths in .HOD files. The extracted files contain the dockpath/hardpoint/MRKR information, and can be edited in any text editor.  
  
See "HW2_DockLaunchLatchPathsRDNHelp.pdf" in the [RDN Toolkit](Tool;-RDN-Tools) for help on creating dockpaths. Also see the post by Deionarra on page 5 post 15 of [this thread](http://web.archive.org/web/http://forums.relicnews.com/archive/index.php?t-73876.html).  
  
**Extracting existing hardpoints:**  
`HManager.exe -r [InputHodFile] [OutputHardpointFile]`  
  
**Inserting new hardpoints:**  
`HManager.exe -w [InputHodFile] [InputHardpointFile] [OutputHodFile]`  
  
**Extracting existing dockpaths:**  
`HManager.exe -rd [InputHodFile] [OutputDockFile]`  
  
**Inserting new dockpaths:**  
`HManager.exe -wd [InputHodFile] [InputDockFile] [OutputHodFile]`  
  
**Extracting existing MRKR chunks:**  
`HManager.exe -rm [InputHodFile] [OutputMarkerFile]`  
  
**Inserting new MRKR chunks:**  
`HManager.exe -wm [InputHodFile] [InputMarkerFile] [OutputHodFile]`  
  
#### Related Pages

[Tutorials](Tutorial-Reference)

[Hardpoint Editor Available!!!](http://web.archive.org/web/http://forums.relicnews.com/archive/index.php?t-19777.html)

[text-based dockpath editor](http://web.archive.org/web/http://forums.relicnews.com/archive/index.php?t-22032.html)

## Comments

## Page Status
Updated Formatting? Initial  
Updated for HWRM? Initial  
