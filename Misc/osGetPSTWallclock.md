# [Function](functions): [[float]] osGetPSTWallclock();
returns the current PST or PDT time in seconds since midnight

### See Also

* [[osGetPSTWallclock]]
* [[osUnixTimeToTimestamp]]

|  |  |
| :---: | :---- |
| Threat Level | *No threat level specified* |
| Permissions | *No permissions specified* |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osGetPSTWallclock Script Example
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to hear osGetPSTWallclock running.");
    }

    touch_start(integer number)
    {
        llSay(PUBLIC_CHANNEL, "Clicked at " + (string)osGetPSTWallclock());
    }
}
```

## Notes
This is replacement for llGetWallclock for those who need PST/PDT time, since llGetWallClock() returns the region  machine local time. Note also that this functions do return a fractional part. Use llRound() to get integer seconds
added 2019, April 8

## See Also
### Functions
   * [[osUnixTimeToTimestamp]]

---
