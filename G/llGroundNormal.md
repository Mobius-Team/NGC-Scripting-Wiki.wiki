# [Function](functions): [[vector]] llGroundNormal( [[vector]] offset );
Returns a vector representing the ground surface normal vector directly below the current position offset by the vector offset.

   * [[vector]] **offset** – Offset relative to the prim's position, expressed in local coordinates.

This function is defined as:

```LSL
vector llGroundNormal(vector offset)
{
    vector slope = llGroundSlope(offset);
    return <slope.x, slope.y, 1.0>;
}
```

## Notes
* There seems to some confusion be between a [Surface Normal](http://en.wikipedia.org/wiki/Normal_%28geometry%29) (the direction from the surface) and [Normalized Vector](http://en.wikipedia.org/wiki/Unit_vector) (a vector with a magnitude of 1.0, AKA Unit Vector). This function does **not** return a unit vector. Surface normals may encode additional information in the magnitude of the vector. If you need a Unit Vector, simply use [[llVecNorm]].

## See Also
### Functions
* [[llGround]] – Gets the ground height
   * [[llGroundContour]] – Gets the ground contour
   * [[llGroundSlope]] – Gets the ground slope
