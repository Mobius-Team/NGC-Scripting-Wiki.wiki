# [Constant](constants): [[integer]] AGENT_CROUCHING = 0x400;
Used with [[llGetAgentInfo]] to determine if the avatar is crouching.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x400` (1024) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    // This is a code fragment only
    if (llGetAgentInfo( llGetOwner() ) & AGENT_CROUCHING)    
        llSay(0, "I'm getting backache.");
```

## See Also
### Functions
* [[llGetAgentInfo]]
### Events
* [[changed]] – -->
### Constants
<!---->
