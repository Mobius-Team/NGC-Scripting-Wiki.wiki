# [Function](functions): [[integer]] llDetectedLinkNumber( [[integer]] number );
Returns the link number (integer) of the triggered event (touches and collisions only) specified by number. Returns 0 for non-linked objects, 1 for the root prim, and 2+ for child prims. Returns 0 if not supported by the event.

   * [[integer]] **number** – Index of the detection information.

For touch and collision categories of events only.

## Examples
### Example 1
```LSL
default
{
    // Drop this script into the root prim of of a build
    // Touch any prim to learn its link number
    touch_start(integer num_detected)
    {
        llOwnerSay("Link number clicked: " + (string)llDetectedLinkNumber(0));       
    }
}
```

## See Also
### Functions
* [[llDetectedTouchFace]]
### Events
* [touch_start](https://wiki.secondlife.com/wiki/touch_start)
   * [touch](https://wiki.secondlife.com/wiki/touch)
   * [touch_end](https://wiki.secondlife.com/wiki/touch_end)
   * [collision_start](https://wiki.secondlife.com/wiki/collision_start)
   * [collision](https://wiki.secondlife.com/wiki/collision)
   * [collision_end](https://wiki.secondlife.com/wiki/collision_end)
