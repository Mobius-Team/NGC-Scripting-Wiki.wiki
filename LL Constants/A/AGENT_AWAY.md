# [Constant](constants): [[integer]] AGENT_AWAY = 0x40;
Used with [[llGetAgentInfo]] to determine if the avatar is in 'away' mode, which indicates they toggled away or have been inactive for too long.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x40` (64) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
```LSL
    // This is a code fragment only
    if (llGetAgentInfo( llGetOwner() ) & AGENT_AWAY)    
        llSay(0, "Hello fairies!");
```

## See Also
### Functions
* [[llGetAgentInfo]]
