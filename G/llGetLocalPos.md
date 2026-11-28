# [Function](functions): [[vector]] llGetLocalPos();
Returns a position vector relative to the root prim. If called from the root prim, it returns the global region position (or the position relative to the attachment point if attached).

If called from the root prim it returns the [position in the region](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Region) unless it is [[attached|llGetAttached]] to which it returns the position relative to the [attach point](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Attachments).

## Examples
### Example 1
```LSL
default
{
    touch_start(integer vIntTouched)
    {
        string vStrMessage = "The touched prim is ";
        if (llDetectedLinkNumber(0) > 1)
        {
            vStrMessage += (string)llVecMag(llGetLocalPos()) + "m from ";
        }
        llSay(0, vStrMessage + "the root prim");
    }
}
```

## Notes
There is no function to set the position of a prim local to itself.
To set the position of a prim local to itself you would have to do something like:

```LSL
SetPositionLocalToCurrentPosition(vector local_position)
{
    llSetPos(llGetLocalPos() + (local_position * llGetLocalRot()));
}
```

Or:

```LSL
SetPositionLocalToCurrentPosition(vector local_position)
{
    llSetPos(llGetPos() + (local_position * llGetRot()));
}
```

## See Also
### Functions
* [[llGetRootPosition]] – Gets the root prims global position
   * [[llGetPos]] – Gets the prims global position
   * [[llSetPos]] – Sets the prims global position
