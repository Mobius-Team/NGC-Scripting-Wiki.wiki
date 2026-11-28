# [Function](functions): [[integer]] llGetRegionFlags();
Returns an integer bitfield representing the region flags (REGION_FLAG_*) currently enabled for the region containing the object.

Only a small number of flags are actually used; the rest (shown below in strike-through) are always zero.  In particular, it is not possible to detect the status of "Allow Land Resell", "Allow Land Join/Divide", or "Block Land Show in Search"; nor, obviously, it is possible for a script to detect that "Disable Scripts" has been set.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        if( llGetRegionFlags() & REGION_FLAG_SANDBOX )
        {
            llOwnerSay("Region is a sandbox.");
        }
        else
        {
            llOwnerSay("Region is not a sandbox.");
        }
    }
}
```

## See Also
### Functions
* [[llGetEnv]] – for region settings that don't fit in a flag
   * [[llGetParcelFlags]]
   * [[llRequestSimulatorData]]
