# [Constant](constants): [[integer]] AGENT_ALWAYS_RUN = 0x1000;
Used with [[llGetAgentInfo]] to determine if the queried avatar has 'Always Run' enabled or is using tap-tap-hold.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x1000` (4096) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    // This is a code fragment only
    if (llGetAgentInfo( llGetOwner() ) & AGENT_ALWAYS_RUN)    
        llSay(0, "Give me a rest!");
```

## See Also
### Functions
* [[llGetAgentInfo]]
