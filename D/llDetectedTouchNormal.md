# [Function](functions): [[vector]] llDetectedTouchNormal( [[integer]] index );
Returns the surface normal vector (perpendicular to the surface) at the touched location specified by index. Can be used with [[llDetectedTouchBinormal]] to determine the tangent space.

   * [[integer]] **index** – Index of the detection information.

For the touch category of events only. The prim that was touched may not be the prim receiving the event, use [[llDetectedLinkNumber]] to check for this; likewise you can use [[llDetectedTouchFace]] to determine which face was touched.To find the third tangent vector, [cross](https://wiki.secondlife.com/wiki/LSL_Cross_Product) the [[binormal|llDetectedTouchBinormal]] with this vector.

## Caveats
* `TOUCH_INVALID_VECTOR` is returned when...
   * The avatar's viewer does not support face touch detection.
      * To check if face touch detection is supported check the return of [[llDetectedTouchFace]].
   * The touch has moved off the surface of the prim.
   * The event triggered is not a touch event.
* The rotation of a legacy sphere prim does not influence touch normal like it does with other legacy prims.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_num)
    {
        llOwnerSay((string)llDetectedTouchNormal(0)); //Says the vector where the touched face is pointing to.
    }
}
```

## Notes
```LSL
touch_start(integer total_number){
    // rotates the prim, so the touched position points upwards
    llSetRot(llGetRot()*llRotBetween(llDetectedTouchNormal(0),<0,0,1>));
}
```

## See Also
### Functions
* [[llDetectedLinkNumber]]
   * [[llDetectedTouchFace]]
   * [[llDetectedTouchST]]
   * [[llDetectedTouchUV]]
   * [[llDetectedTouchPos]]
   * [[llDetectedTouchBinormal]]
### Events
* [touch_start](https://wiki.secondlife.com/wiki/touch_start)
   * [touch](https://wiki.secondlife.com/wiki/touch)
   * [touch_end](https://wiki.secondlife.com/wiki/touch_end)
