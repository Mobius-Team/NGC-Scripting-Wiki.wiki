# [Constant](constants): [[integer]] AGENT_FLOATING_VIA_SCRIPTED_ATTACHMENT = 0x8000;
Used with [[llGetAgentInfo]] to determine if the avatar is floating or hovering because of a scripted attachment using either [[llSetHoverHeight]] or [[llGroundRepel]].

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x8000` (32768) |
| Used with | [[llGetAgentInfo]] |

## Caveats
Not available until server v2024.11-Apple_Cobbler

## Examples
### Example 1
```LSL
    // This is a code fragment only
    if (llGetAgentInfo( llGetOwner() ) & AGENT_FLOATING_VIA_SCRIPTED_ATTACHMENT)    
        llSay(0, "You're walking on air!");
```

## See Also
### Functions
* [[llGetAgentInfo]]
