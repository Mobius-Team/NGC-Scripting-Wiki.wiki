# [Constant](constants): [[integer]] AGENT_TYPING = 0x200;
Used with [[llGetAgentInfo]] to determine if the avatar is typing.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x200` (512) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    // This is a code fragment only
    if (llGetAgentInfo( llGetOwner() ) & AGENT_AWAY)    
        llSay(0, "Oh my poor fingers");
```

## See Also
### Functions
* [[llGetAgentInfo]]
### Events
* [[changed]] – -->
### Constants
<!---->
