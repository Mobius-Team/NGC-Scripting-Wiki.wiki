# [Function](functions): [[list]] llGetEnvironment( [[vector]] pos, [[list]] params );
Returns a list containing the current environment parameters for the parcel or region at pos, retrieved in the order specified by params.

   * [[vector]] **pos** – Position vector in region coordinates (X/Y determine the parcel, or region if X/Y are -1; Z determines the sky track altitude).
   * [[list]] **params** – A list of environmental attributes to retrieve.

If an unknown rule is encountered in the parameter list an error is sent to the debug channel.

## Caveats
* If the script can not run in the requested parcel, this function returns an empty list and issues a warning in the debug channel.
* [SKY_LIGHT](https://wiki.secondlife.com/wiki/SKY_LIGHT)'s param *fade_color* does not return a clamped value, meaning an unusually bright scene will cause it to return an out-of-bounds color. (This can be fixed by clamping the value manually, but this should really return a clamped value).

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        list environment = llGetEnvironment(llGetPos(), [SKY_TRACKS, SKY_AMBIENT, SKY_CLOUDS]);
        llOwnerSay(llDumpList2String(environment, ", "));
    }
}
```

## See Also
### Functions
* [[llSetAgentEnvironment]]
   * [[llSetEnvironment]]
   * [[llReplaceAgentEnvironment]]
   * [[llReplaceEnvironment]]
   * [[llGetSunDirection]]
   * [[llGetRegionSunDirection]]
   * [[llGetMoonDirection]]
   * [[llGetRegionMoonDirection]]
   * [[llGetSunRotation]]
   * [[llGetRegionSunRotation]]
   * [[llGetMoonRotation]]
   * [[llGetRegionMoonRotation]]
   * [[llGetDayLength]]
   * [[llGetRegionDayLength]]
   * [[llGetDayOffset]]
   * [[llGetRegionDayOffset]]
   * [[llGetTimeOfDay]]
   * [[llGetRegionTimeOfDay]]
