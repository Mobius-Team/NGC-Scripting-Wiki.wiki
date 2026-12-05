# [Constant](constants): [[integer]] CHANGED_MEDIA = 0x800;
Prim Media on the prim has changed.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x800` (2048) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_MEDIA) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The prims media has changed.");
        }
    }
}
```

## See Also
### Functions
* [[llSetPrimMediaParams]]
* [[llClearPrimMedia]]
### Events
* [[changed]]
