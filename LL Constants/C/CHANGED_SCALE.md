# [Constant](constants): [[integer]] CHANGED_SCALE = 0x8;
Prim scale of at least one prim in the linked object has changed. Only the root prim receives this event.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x8` (8) |
| Used with | [[changed]] |

## Caveats
* Changes in scale for child prims will trigger this event in the root.

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_SCALE) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The prims size has changed.");
        }
    }
}
```

## See Also
### Functions
* [[llSetScale]]
* [[llSetPrimitiveParams]] – [[PRIM_SIZE]]
* [[llSetLinkPrimitiveParams]] – [[PRIM_SIZE]]
### Events
* [[changed]]
