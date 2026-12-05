# [Constant](constants): [[integer]] CHANGED_REGION = 0x100;
Object has changed regions by crossing a boundary or teleporting (if attached). Triggers only in the root prim of a linkset.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x100` (256) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_REGION) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The region the object is in has changed.");
        }
    }
}
```

## See Also
### Functions
* [[llGetRegionName]]
### Events
* [[changed]]
