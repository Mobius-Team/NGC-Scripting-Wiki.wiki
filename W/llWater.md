# [Function](functions): [[float]] llWater( [[vector]] offset );
Returns a float representing the water height directly below the prim's position offset by the vector offset.

   * [[vector]] **offset** – Offset relative to the prim's position, expressed in local coordinates.

Water height is constant across each entire sim and is typically 20 meters but not always.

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
* [[llGround]] – Gets the ground height
   * [[llWind]] – Gets the wind velocity
   * [[llCloud]] – Gets the cloud density
