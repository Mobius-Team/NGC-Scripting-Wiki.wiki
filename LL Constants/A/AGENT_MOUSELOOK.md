# [Constant](constants): [[integer]] AGENT_MOUSELOOK = 0x8;
Used with [[llGetAgentInfo]] to determine if the avatar is in mouselook.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x8` (8) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    // This is a code fragment only
    if (llGetAgentInfo( llGetOwner() ) & AGENT_MOUSELOOK)    
        llSay(0, "Wee tim'rous beastie, where art thou?");
```

## See Also
### Functions
* [[llGetAgentInfo]]
### Events
* [[changed]] – -->
### Constants
<!---->
