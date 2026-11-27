# [Function](functions): [[float]] osRound( [[float]] value, [[integer]] ndigits );
returns the value rounded to the number with a number if decimal places set by ndigits.

ndigits = 0 is same as llRound(), max value is 15.

|  |  |
| :---: | :---- |
| Threat Level | *No threat level specified* |
| Permissions | *No permissions specified* |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osRound Script Exemple
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osRound usage.");
    }

    touch_start(integer n)
    {
        float value = llFrand(1000.0);
        float round = osRound(value, 3);
        llOwnerSay("osRound(value, 3) of \"" + (string)value + "\" is \"" + (string)round + "\"");
    }
}
```

## Notes
note that ll*Say do llRound(value,6) by default so you can't test with them..

---
