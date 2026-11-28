# [Function](functions): [[vector]] llGroundContour( [[vector]] offset );
Returns a vector representing the ground contour direction (the direction with no change in elevation) directly below the prim's position offset by the vector offset.

   * [[vector]] **offset** – Offset relative to the prim's position, expressed in local coordinates.

This function is defined as:

```LSL
vector llGroundContour(vector offset)
{
    vector slope = llGroundSlope(offset);
    return <-slope.y, slope.x, 0.0>;
}
```

## See Also
### Functions
* [[llGround]] – Gets the ground height
   * [[llGroundNormal]] – Gets the ground normal
   * [[llGroundSlope]] – Gets the ground slope
