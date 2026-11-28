# [Function](functions): llSetCameraAtOffset( [[vector]] offset );
Sets the target offset vector (in local coordinates) that a seated avatar's camera will look at.

   * [[vector]] **offset** – Offset position vector in local coordinates relative to the prim.

This is the point the camera looks at, not the [[position of the camera's eye|llSetCameraEyeOffset]].

## Caveats
* Setting this will not update the cameras of seated avatars, it will only effect avatars that subsequently sit down. The camera settings have to be prepared in advance.
* The **offset** is [locally relative](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Local) to the object, if you want it relative to the seated [avatar](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Agent) (which likely has a custom sit rotation and offset) or the [region](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Region), you must do the computation yourself.
* [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR) **offset** will cancel any offset.
* Camera focus set by this function is a **Prim Property**. **It will survive the script** and it will survive prim taking and prim rezzing

## Examples
### Example 1
```LSL
// Set the seated avatar looking at an arbitrary direction
// Look over the avatar's shoulders from behind once it sits down

back_view(float degrees)
{
     rotation sitRot = llAxisAngle2Rot(<0, 0, 1>, degrees * DEG_TO_RAD);
    
     llSitTarget(<0, 0, 0.1>, sitRot);
        
     llSetCameraEyeOffset(<-2, 0, 1> * sitRot);
     llSetCameraAtOffset(<2, 0, 1> * sitRot);
}

default
{
    state_entry()
    {
        back_view( 208 );
        llSay(0, "Please sit down");
    }
}
```

## See Also
### Functions
* [[llSetLinkCamera]]
   * [[llSetCameraEyeOffset]]
   * [[llForceMouselook]]
   * [[llSetCameraParams]]
