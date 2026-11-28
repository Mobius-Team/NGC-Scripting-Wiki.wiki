# [Function](functions): [[integer]] llSetRegionPos( [[vector]] position );
Tries to move the entire object so that its root prim is within 0.1m of the vector position (underground positions are set to ground level). Returns TRUE on success or FALSE on failure.

   * [[vector]] **position** – Target position vector in region coordinates (can cross up to 10m over a region border).

The object with the script will move the root prim position to the given location. The position is any position within the region. If the position is below ground, it will be set to the ground level at that X,Y spot. The function has no delay or throttle.
* Returns [TRUE](https://wiki.secondlife.com/wiki/TRUE) if the object is successfully placed within 0.1 m of position.
* Returns [FALSE](https://wiki.secondlife.com/wiki/FALSE) and does not move the object if...
   * **position** is more than 10m off region or above 4096m.
      * The x & y components of **position** must be in the range [-10.0, 266.0].
      * The z component must be in the range [0.0, 4096].
   * the object is dynamic (has [physics enabled](https://wiki.secondlife.com/wiki/STATUS_PHYSICS)).
   * the object can not move to position due to parcel/region restrictions (object entry rules, prim limits, bans, etc).
   * the object is an avatar attachment.
* Returns [FALSE](https://wiki.secondlife.com/wiki/FALSE) if the position is a point more than 0.1 m below region ground level, but the object will still be moved so that the midpoint of the root prim is snapped to the ground. If the point is less than 0.1 m below ground, the object is moved as before and [TRUE](https://wiki.secondlife.com/wiki/TRUE) is returned as per the first case.

Only if [TRUE](https://wiki.secondlife.com/wiki/TRUE) is returned does the object move, if [FALSE](https://wiki.secondlife.com/wiki/FALSE) is returned, the object does not change position. (Spec does not quite agree, if object tries to go underground, the spec says it moves to ground level with the provided X and Y.)

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        vector currentPosition = llGetPos();

        // check whether the object has successfully been moved
        // to the center of the sim at the same height
        integer hasMoved = llSetRegionPos(<128.0, 128.0, currentPosition.z>);

        if (hasMoved)
        {
            llOwnerSay("My new position is now:\n"
                + "http://maps.secondlife.com/secondlife/" + llEscapeURL(llGetRegionName())
                + "/128/128/" + (string)llRound(currentPosition.z) + "/");
        }
        else if ( currentPosition.z < llGround(ZERO_VECTOR) )
        {
            llOwnerSay("My new position is now:\n"
                + "http://maps.secondlife.com/secondlife/" + llEscapeURL(llGetRegionName())
                + "/128/128/" + (string)llCeil(llGround(ZERO_VECTOR)) + "/");
        }
        else
            llOwnerSay("Move was not possible!");
    }
}
```

## Notes
This function is intended to replace [WarpPos](https://wiki.secondlife.com/wiki/WarpPos).

## See Also
### Functions
* [[llGetLocalPos]] – Returns the prim's local position if it is attached or non-root (otherwise it returns the global position)
   * [[llGetRootPosition]] – Gets the root prims position
   * [[llGetPos]] – Returns the prim's global position, even if it is attached or non-root
   * [[llSetPos]]
   * [[llEdgeOfWorld]]
