# [Function](functions): osGetParcelIDs();
This function returns a list of the parcel global ids of all parcels in region.

|  |  |
| :---: | :---- |
| Threat Level | none |
| Permissions | `none` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
default
{
    touch_start(integer blabla)
    {
        list ids = osGetParcelIDs();
        integer count = llGetListLength(ids);
        integer i = 0;
        while (i < count)
        {
            list tmp = osGetParcelDetails(llList2Key(ids,i++),[PARCEL_DETAILS_OWNER,PARCEL_DETAILS_NAME,PARCEL_DETAILS_AREA]);
            llSay(0,"** "+llDumpList2String(tmp," "));
        }
    }
}
```

## Notes
This function was added in 0.9.3.0

---
