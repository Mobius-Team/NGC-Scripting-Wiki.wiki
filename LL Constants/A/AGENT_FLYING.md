# [Constant](constants): [[integer]] AGENT_FLYING = 0x1;
Used with [[llGetAgentInfo]] to determine if the queried avatar is flying or hovering.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x1` (1) |
| Used with | [[llGetAgentInfo]] |

## Examples
### Example 1
Count how many people are currently flying within this parcel

```LSL
// On touch, say how many avatars are currently flying within this parcel
default
{
    touch_start(integer total_number)
    {
        list AgentList = llGetAgentList(AGENT_LIST_PARCEL, [] );
        integer CountAll = (AgentList != [] );
        integer CountFlying;
        key AgentKey;
        while (CountAll)
        {
            AgentKey = llList2Key(AgentList, --CountAll);
            if (llGetAgentInfo(AgentKey) & AGENT_FLYING)       ++CountFlying;
        }
        llSay(0, (string) CountFlying + " avatars are currently flying within this parcel" );
    }
}
```

## See Also
### Functions
* [[llGetAgentInfo]]
