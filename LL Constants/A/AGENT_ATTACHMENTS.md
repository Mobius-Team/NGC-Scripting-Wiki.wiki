# [Constant](constants): [[integer]] AGENT_ATTACHMENTS = 0x2;
Used with [[llGetAgentInfo]] to determine if the queried avatar has attachments.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x2` (2) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    // This is a code fragment only
    if (!(llGetAgentInfo(llGetOwner()) & AGENT_ATTACHMENTS))
    {   
        llSay(0, "My attachments have fallen off");
    }
```

## See Also
### Functions
* [[llGetAgentInfo]]
### Events
* [[changed]] – -->
### Constants
<!---->
