# [Constant](constants): [[integer]] CHANGED_REGION_START = 0x400;
The region containing the object has just come online.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x400` (1024) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
    //  note that it's & and not &&... it's bitwise!
        if (change & CHANGED_REGION_START)
        {
            key owner = llGetOwner();
            string region = llGetRegionName();
            llInstantMessage(owner, "Region '" + region + "' has restarted.");
        }
    }
}
```

## Notes
When a region is (re)started all [HTTP server](https://wiki.secondlife.com/wiki/http_request) URLs are automatically released and invalidated.

## See Also
### Functions
* [[llRequestSimulatorData]]
### Events
* [[changed]]
