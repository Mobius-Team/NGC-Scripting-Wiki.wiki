# [Function](functions): [[float]] llGetSimStats( [[integer]] stat_type );
Returns a float containing the value of the requested region statistic specified by stat_type.

   * [[integer]] **stat_type** – SIM_STAT_* flag of the statistic to retrieve.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num_detected)
    {
        float pct_chars_stepped = llGetSimStats(SIM_STAT_PCT_CHARS_STEPPED);
        llSay(0,
            "The percentage of pathfinding characters updated each frame was "
            + (string)pct_chars_stepped + "averaged over the last minute. The "
            + "value corresponds to the 'Characters Updated' stat in the "
            + "viewer's Statistics Bar. ");
    }
}
```

## See Also
### Functions
* [[llAbs]] – [[integer]] version of llFabs
