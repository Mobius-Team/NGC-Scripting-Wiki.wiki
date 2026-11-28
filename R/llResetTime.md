# [Function](functions): llResetTime();
Resets the script's elapsed time timer back to zero.

## Caveats
* Script time resets when...
   * Script reset (user or [[llResetScript]] or [[llResetOtherScript]])
   * Call to either [[llResetTime]] or [[llGetAndResetTime]]
* Script time measures real world time, it is unaffected by time dilation.

## Examples
### Example 1
```LSL
default {
    state_entry()
    {
        llResetTime();
    }
    touch_start(integer num_touch)
    {
        float time = llGetTime(); //Instead getting, and then resetting the time, we could use llGetAndReset() to accomplish the same thing.
        llResetTime();
        llSay(0,(string)time + " seconds have elapsed since the last touch." );
    }
}
```

## See Also
### Functions
* [[llGetTime]]
   * [[llGetAndResetTime]]
