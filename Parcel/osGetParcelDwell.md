# [Function](functions): [[integer]] osGetParcelDwell( [[vector]] pos );
This function allows you to get parcel dwell.
Alternatively you can also use **PARCEL_DETAILS_DWELL** with the function **llGetParcelDetails.**

|  |  |
| :---: | :---- |
| Threat Level | This function does not do a threat level check |
| Permissions | `Use of this function is always allowed by default` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osGetParcelDwell Script Exemple
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osGetParcelDwell usage.");
    }

    touch_start(integer number)
    {
        vector position = llGetPos();
        list details = llGetParcelDetails(position, [PARCEL_DETAILS_NAME]);
        llSay(PUBLIC_CHANNEL, "Total dwell on parcel " + llList2String(details, 0) + " is " + osGetParcelDwell(position));
    }
}
```
### Example 2
**And with PARCEL_DETAILS_DWELL**

```LSL
//
// PARCEL_DETAILS_DWELL Script Exemple
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see PARCEL_DETAILS_DWELL usage.");
    }

    touch_start(integer number)
    {
        list details = llGetParcelDetails(llGetPos(), [PARCEL_DETAILS_NAME, PARCEL_DETAILS_DWELL]);
        llSay(PUBLIC_CHANNEL, "Total dwell on parcel " + llList2String(details, 0) + " is " + llList2String(details, 1));
    }
}
```

## Notes
This function was added in 0.9.1.0 Dev. July, 26 2019.

---
