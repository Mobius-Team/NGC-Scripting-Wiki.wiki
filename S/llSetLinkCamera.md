# [Function](functions): llSetLinkCamera( [[integer]] link, [[vector]] eye, [[vector]] at );
Sets the camera eye position offset eye and looking-at position offset at for avatars who sit on the linked prim link.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[vector]] **eye** – Eye offset position vector in local coordinates relative to the prim.
   * [[vector]] **at** – Look-at offset position vector in local coordinates relative to the prim.

## Caveats
* Setting this will not update the cameras of seated avatars, it will only effect avatars that subsequently sit down. The camera settings have to be prepared in advance.
* The offsets **at** and **eye** are [locally relative](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Local) to the prim, if you want it relative to the seated [avatar](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Agent) (which likely has a custom sit rotation and offset) or the [region](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Region), you must do the computation yourself.

Camera position and focus set by this function is a **Prim Property**. **It will survive the script** and it will survive prim taking and prim rezzing

## See Also
### Functions
* [[llSetCameraAtOffset]]
   * [[llSetCameraEyeOffset]]
   * [[llForceMouselook]]
   * [[llSetCameraParams]]
