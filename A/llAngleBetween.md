# [Function](functions): [[float]] llAngleBetween( [[rotation]] start_rot, [[rotation]] end_rot );
Returns the angle, in radians, between rotations start_rot and and end_rot.

   * [[rotation]] **start_rot** – Starting rotation.
   * [[rotation]] **end_rot** – Ending rotation.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        rotation currentRootRotation = llGetRootRotation();
        float angle = llAngleBetween(ZERO_ROTATION, currentRootRotation);

        // PUBLIC_CHANNEL has the integer value 0
        llSay(PUBLIC_CHANNEL,
            "llAngleBetween(ZERO_ROTATION, " + (string)currentRootRotation + ") = " + (string)angle);
    }
}
```

## See Also
### Functions
* [[llRotBetween]]
   * [[llRot2Angle]] – Similar functionality used for the Axis-Angle format
