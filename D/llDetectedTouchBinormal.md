# [Function](functions): [[vector]] llDetectedTouchBinormal( [[integer]] index );
Returns the surface binormal vector (tangent to the surface, pointing along the positive T (V) direction of tangent space) at the touched location specified by index. Can be used with [[llDetectedTouchNormal]] to determine the tangent space.

   * [[integer]] **index** – Index of the detection information.

For the touch category of events only. The prim that was touched may not be the prim receiving the event, use [[llDetectedLinkNumber]] to check for this; likewise you can use [[llDetectedTouchFace]] to determine which face was touched.To find the third tangent vector, [cross](https://wiki.secondlife.com/wiki/LSL_Cross_Product) this vector with the [[normal|llDetectedTouchNormal]].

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
    touch_start(integer total_num)
    {
        llOwnerSay((string)llDetectedTouchBinormal(0));
    }
}
```

## See Also
### Functions
* [[llDetectedLinkNumber]]
   * [[llDetectedTouchFace]]
   * [[llDetectedTouchST]]
   * [[llDetectedTouchUV]]
   * [[llDetectedTouchPos]]
   * [[llDetectedTouchNormal]]
### Events
* [touch_start](https://wiki.secondlife.com/wiki/touch_start)
   * [touch](https://wiki.secondlife.com/wiki/touch)
   * [touch_end](https://wiki.secondlife.com/wiki/touch_end)
