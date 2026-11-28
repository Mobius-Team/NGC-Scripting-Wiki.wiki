# [Function](functions): [[vector]] llGetPos();
Returns a vector representing the current position of the object in region coordinates.

## Caveats
* When called from the root of an attachment, returns the wearer's region position. To see the position used, enable **Develop>Avatar>Display Agent Target** and use the red crosshair. If the avatar is sitting on an object, the red crosshair may be hidden by the white one, in the same position.

* When called in an attachment's child prim, the position given is again relative to the *avatar's* root position and rotation, but with the offset from the root prim added. Visually, the reported position will only be correct if the object's root is attached to [ATTACH_AVATAR_CENTER](https://wiki.secondlife.com/wiki/ATTACH_AVATAR_CENTER), at [ZERO_ROTATION](https://wiki.secondlife.com/wiki/ZERO_ROTATION) and [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR). Moving the attachment's root or changing the attachment point will not affect the reported position. Avatar animation is invisible to the simulator, so it also does not affect the reported position.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        // When touched, check the position of
        // the object, save it to "position",
        // then convert it into a string and
        // say it.
        vector position = llGetPos();
        llSay(0, (string)position);
    }
}
```
### Example 2
```LSL
default
{
    on_rez(integer param)
    {
        // Adding .x .y or .z after the vector name can be used to get the float value of just that axis.
        vector pos = llGetPos();
        float Z = pos.z; // <--- Like this.
        if(Z > 500.0)
        llOwnerSay("Oooh! I'm up high!");
    }
}
```

## See Also
### Functions
* [[llGetLocalPos]] – Gets the prim [local](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Local) position
   * [[llGetPrimitiveParams]] – Gets prim properties
   * [[llGetRootPosition]] – Gets the root prims position
   * [[llSetPos]] – Sets the prim position
   * [[llSetPrimitiveParams]] – Sets prim properties
   * [[llSetLinkPrimitiveParams]] – Sets linked prim properties
