# [Function](functions): [[string]] osUnixTimeToTimestamp( [[integer]] epoch );
This function allows an input Unix time to be converted to an llGetTimeStamp() format. 

Please note that there will be no second fractions. 

This is because the implementation works with seconds only.

### See Also

* [[osGetPSTWallclock]]
* [[osUnixTimeToTimestamp]]

|  |  |
| :---: | :---- |
| Threat Level | VeryLow |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osUnixTimeToTimestamp Script Example
// Author: djphil
//
 
default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osUnixTimeToTimestamp usage.");
    }
 
    touch_start(integer number)
    {
        integer epoch = llGetUnixTime();
        llSay(PUBLIC_CHANNEL, "Clicked at " + osUnixTimeToTimestamp(epoch));
    }
}
```

## Notes
This function was added in 0.7.2-post-fixes

## See Also
### Functions
   * [[osGetPSTWallclock]]

---
