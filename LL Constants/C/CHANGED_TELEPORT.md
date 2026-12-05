# [Constant](constants): [[integer]] CHANGED_TELEPORT = 0x200;
Avatar this object is attached to has teleported. Triggers only in the root prim of an attachment. Does not occur for child prims or 'sit teleports'. If scripts are disabled at the destination, the event queues and triggers after moving to a script-enabled parcel.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x200` (512) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_TELEPORT) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The object has been teleported while attached.");
        }
    }
}
```

## See Also
### Functions
* [[llTeleportAgentHome]]
### Events
* [[changed]]
