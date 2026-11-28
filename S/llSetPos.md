# [Function](functions): llSetPos( [[vector]] pos );
Moves the non-physical object or prim toward the vector pos (up to 10m). If called in a child prim, pos is treated as root-relative; if called from the root prim, the entire object is moved.

   * [[vector]] **pos** – Position vector to move to (in region coordinates, or local coordinates if in a child prim).

This function is available for nonphysical root prims and all child prims. It has no effect on the root prim if the object is physical.

### Coordinate Frame

* Root prims (or single prim objects)
   * Attached
      * **pos** is a [local coordinate](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Local) relative to the attach point.
   * Not attached
      * **pos** is a [region coordinate](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Region).
* Child prims (non root prims)
   * **pos** is a [local coordinate](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Local) relative to the root prim.

Movement is capped to 10m per call for unattached root prims.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.
* Because of the intermixing of local and regional coordinates with this function, when a prims position is wanted it is best to use [[llGetLocalPos]].
* This function does not work in the root prim of physical objects. Use a physical function like [[llMoveToTarget]] instead.
* If you have explicitally set your object as "static obstacle" for pathfinding , the function will fail with the error in the debug channel:
   * "Unable to set prim position or scale: object contributes to the navmesh."
* The function cannot move a world object below the region ground level, and the midpoint of the root will be snapped to the ground instead.

## Examples
### Example 1
This function has a movement cap of 10m and a time delay of 0.2 seconds per call. Please consider using [[llSetRegionPos]] and/or [[llSetLinkPrimitiveParamsFast]] instead.

```LSL
//Move the object up 1m when someone touches it.
default {
     touch_start(integer i) {
          llSetPos(llGetPos() + <0,0,1>);
     }
}
// to bypass the small movement bug use this
// - created by Madpeter Zond
// notes: it does not check if the movement would go out of limit range for linked prims
llSetLocalPos(vector offset)
{
    vector save = offset;
    if(offset.x < 0.0) offset.x -= 1;
    else offset.x += 1;
    if(offset.y < 0.0) offset.y -= 1;
    else offset.y += 1;
    if(offset.z < 0.0) offset.z -= 1;
    else offset.z += 1;
    llSetPos(offset);
    llSetPos(save);    
}
```

## Notes
Multiple movement commands can be chained together with [[llSetPrimitiveParams]] and [PRIM_POSITION](https://wiki.secondlife.com/wiki/PRIM_POSITION). The advantage of doing this is that the script only sleeps once per function call instead of once per movement.

## See Also
### Functions
* [[llSetRegionPos]] – Sets position of object to any position within the region.
   * [[llGetLocalPos]] – Returns the prim's local position if it is attached or non-root (otherwise it returns the global position)
   * [[llGetRootPosition]] – Gets the root prims position
   * [[llGetPos]] – Returns the prim's global position, even if it is attached or non-root
