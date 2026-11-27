# [Function](functions): osRegionNotice( [[string]] message );
# [Function](functions): osRegionNotice( [[key]] agentID, [[string]] message );
Sends a region notice to the entire current region.

|  |  |
| :---: | :---- |
| Threat Level | VeryHigh |
| Permissions | `ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
/default
{
    state_entry()
    {
        llSay(0,"Touch to send a Notice to the region");
    }
    touch_start(integer total_num)
    {
        string message = "This is a test Notice to this region using osRegionNotice";
        osRegionNotice(message);
    }
}
```

## Notes
The version of osRegionNotice that takes a second argument was added in the 0.9.0.1 version of OpenSimulator.

---
