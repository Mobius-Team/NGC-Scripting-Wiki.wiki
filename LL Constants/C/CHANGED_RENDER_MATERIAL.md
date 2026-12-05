# [Constant](constants): [[integer]] CHANGED_RENDER_MATERIAL = 0x1000;
Render material (prim material ID or material overrides) has changed on one or more faces.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x1000` (4096) |
| Used with | [[changed]] |

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_RENDER_MATERIAL) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The prim's material ID and/or overrides have changed on one or more faces.");
        }
    }
}
```

## See Also
### Functions
* [[llSetRenderMaterial]]
* [[llGetRenderMaterial]]
* [[llSetPrimitiveParams]] – [[PRIM_RENDER_MATERIAL]]
* [[llSetLinkPrimitiveParams]] – [[PRIM_RENDER_MATERIAL]]
### Events
* [[changed]]
