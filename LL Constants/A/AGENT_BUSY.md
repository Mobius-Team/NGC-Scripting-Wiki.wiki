# [Constant](constants): [[integer]] AGENT_BUSY = 0x800;
Used with [[llGetAgentInfo]] to determine if the avatar is in 'busy' mode.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x800` (2048) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    if (llGetAgentInfo( llGetOwner() ) & AGENT_BUSY)    
        llSay(0, "Don't interrupt - I'm busy!");
```

## See Also
### Functions
* [[llGetAgentInfo]]
### Events
* [[changed]] – -->
### Constants
<!---->
