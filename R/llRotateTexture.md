# [Function](functions): llRotateTexture( [[float]] angle, [[integer]] face );
Sets the texture rotation of face to the specified angle (in radians). If face is ALL_SIDES, rotates the texture on all faces.

   * [[float]] **angle** – Rotation angle expressed in radians.
   * [[integer]] **face** – Face number or ALL_SIDES.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number) {
        // Makes the object's texture rotate a quarter of turn
        llRotateTexture(PI_BY_TWO, ALL_SIDES);
    }
}
```

## Notes
This function only sets the absolute orientation of the texture. See [[llSetTextureAnim]] for animations.

## See Also
### Functions
* [[llGetTextureRot]] – Gets the texture rotation
   * [[llSetTextureAnim]] – Animates the texture
