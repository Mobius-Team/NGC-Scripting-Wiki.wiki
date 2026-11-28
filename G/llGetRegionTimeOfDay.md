# [Function](functions): [[float]] llGetRegionTimeOfDay();
Returns a float with subsecond precision representing the elapsed seconds since region environmental midnight or region uptime (whichever is smaller). If the region's sun position is fixed, returns region uptime.

Will return the same result as [[llGetTimeOfDay]] on parcels that use region environment settings.
By default (without custom environment settings), Second Life day cycles are 4 hours long, but can be configured to anywhere between 4 and 168 hours long.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        float tod = llGetRegionTimeOfDay( );
        llOwnerSay("Time since midnight on current region:");
        integer hours = ((integer)tod / 3600) ;
        integer minutes = ((integer)tod / 60) - (hours * 60);
        llOwnerSay((string) tod + " seconds which is "+(string) hours+"h "+(string) minutes+"m"); 
    }
}
```

## See Also
### Functions
* [[llGetSunDirection]]
   * [[llGetTimeOfDay]]
