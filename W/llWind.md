# [Function](functions): [[vector]] llWind( [[vector]] offset );
Returns a vector representing the wind velocity at the prim's position offset by the vector offset.

   * [[vector]] **offset** – Offset relative to the prim's position, expressed in local coordinates.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num)
    {
        llSay(0, "Wind velocity: " + (string)llWind(ZERO_VECTOR));
    }
}
```
### Example 2
```LSL
// wind interpretation as angle and speed
default
{
    state_entry()
    {
        vector windVector = llWind( ZERO_VECTOR);
        float windSpeed = llVecMag( windVector);
        float windDirection = llAtan2( windVector.y, windVector.x);
        integer compassWind = ( 450 - (integer)( RAD_TO_DEG*windDirection))%360;
        llOwnerSay( "\nWind direction: "+(string)compassWind+"°\nWind speed: "+(string)windSpeed+" m/S");
    }
}
```

## Notes
* Each region simulates its own wind with a random seed value, and chaos is scaled by the region's sun position.
   * While the simulation is performed on a 16x16 grid, the wind has perfect resolution anywhere between those cells. (interpolated)
   * This low resolution tends to result in smooth gradients of wind, however sudden and strong changes in wind speed and direction are possible.
   * Vortexes and are also possible, sometimes multiple in the same region.
* Neighboring regions influence each other at the connecting border, which may lead to cascading changes for either region.
* Regions without neighbors exhibit very uniform wind across the whole region.
   * Wind will occasionally change direction over time, but eventually stabilizes toward the new direction.
* Maximum wind speed can reach at least 20m/s.

## See Also
### Functions
* [[llCloud]]
### Articles
* Weather – SL Weather information
   * [Moderated in-world wind](https://wiki.secondlife.com/wiki/User:Dora_Gustafson/moderated_world_wind)
