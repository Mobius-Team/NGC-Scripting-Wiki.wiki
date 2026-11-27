# [Function](functions): [[float]] osGetApparentRegionTime();
Returns region time in seconds since midnight.

|  |  |
| :---: | :---- |
| Threat Level | This function does not do a threat level check |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
//osGetApparentRegionTime() example
//
default
{
    state_entry()
    {
        llSay(0, "Current Apparent Sun Time: "+(string)osGetApparentRegionTime());
    }
}
```

## Notes
Added in 0.9.2

---
