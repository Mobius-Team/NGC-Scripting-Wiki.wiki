# [Function](functions): [[float]] llGround( [[vector]] offset );
Returns a float representing the ground height directly below the prim's position offset by the vector offset.

   * [[vector]] **offset** – Offset relative to the prim's position, expressed in local coordinates.

## Examples
### Example 1
```LSL
// Makes the object land on ground or on water
 
FindGroundOrWater()
{
    vector vTarget = llGetPos();
    vTarget.z = llGround( ZERO_VECTOR );
    float fWaterLevel = llWater( ZERO_VECTOR );
    if( vTarget.z < fWaterLevel )
        vTarget.z = fWaterLevel;
    llSetRegionPos(vTarget);
}

default
{
    touch_start(integer total_number)
    {
        FindGroundOrWater();
    }
}
```

## See Also
### Functions
* [[llGroundContour]] – Gets the ground contour
   * [[llGroundNormal]] – Gets the ground normal
   * [[llGroundSlope]] – Gets the ground slope
   * [[llEdgeOfWorld]] – Returns existence of neighboring sims
