# [Function](functions): [[vector]] llDetectedTouchPos( [[integer]] index );
Returns the vector position where the object was touched (specified by index) in region coordinates, or in screen-space coordinates if the object is attached as a HUD.

   * [[integer]] **index** – Index of the detection information.

For the touch category of events only. The prim that was touched may not be the prim receiving the event, use [[llDetectedLinkNumber]] to check for this; likewise you can use [[llDetectedTouchFace]] to determine which face was touched.

## Caveats
* `TOUCH_INVALID_VECTOR` is returned when...
   * The avatar's viewer does not support face touch detection.
      * To check if face touch detection is supported check the return of [[llDetectedTouchFace]].
   * The touch has moved off the surface of the prim.
   * The event triggered is not a touch event.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        llWhisper(0, "Pos clicked: " + (string)llDetectedTouchPos(0));
    }
}
```
### Example 2
```LSL
vector GetRealTouchPos(vector pos)
{
//  By Ariu Arai for free use to anyone
//  Returns a useful HUD Position Vector from the llDetectedTouchPos(); function
//  USE: vector pos = GetRealTouchPos(llDetectedTouchPos(0)); .. Etc.
//  This function is intended to be used to move child prims to where the user clicks. This does not work on the root prim.

    integer point = llGetAttached();
    vector offset;

    if      (point == ATTACH_HUD_TOP_RIGHT)    offset = <1.0, 0.933,-0.5>;
    else if (point == ATTACH_HUD_TOP_CENTER)   offset = <1.0, 0.000,-0.5>;
    else if (point == ATTACH_HUD_TOP_LEFT)     offset = <1.0,-0.933,-0.5>;
    else if (point == ATTACH_HUD_BOTTOM_LEFT)  offset = <1.0,-0.933, 0.5>;
    else if (point == ATTACH_HUD_BOTTOM)       offset = <1.0, 0.000, 0.5>;
    else if (point == ATTACH_HUD_BOTTOM_RIGHT) offset = <1.0, 0.933, 0.5>;

    //return (pos - llGetLocalPos()) + (offset * llGetLocalRot());
    return ((offset - llGetLocalPos()) + pos) / llGetLocalRot();
}
```

## See Also
### Functions
* [[llDetectedLinkNumber]]
   * [[llDetectedTouchFace]]
   * [[llDetectedTouchST]]
   * [[llDetectedTouchUV]]
   * [[llDetectedTouchNormal]]
   * [[llDetectedTouchBinormal]]
### Events
* [touch_start](https://wiki.secondlife.com/wiki/touch_start)
   * [touch](https://wiki.secondlife.com/wiki/touch)
   * [touch_end](https://wiki.secondlife.com/wiki/touch_end)
