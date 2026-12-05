# [Constant](constants): [[integer]] AGENT_AUTOPILOT = 0x2000;
Used with [[llGetAgentInfo]] to determine if the avatar is in autopilot mode, which is enabled when the user selects 'Go Here' on the ground or uses double-click autopilot.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x2000` (8192) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    if (llGetAgentInfo( llGetOwner() ) & AGENT_AUTOPILOT)    
        llSay(0, "Oops, sorry, don't blame me, it was my auto-pilot!");
```

## See Also
### Functions
* [[llGetAgentInfo]]
