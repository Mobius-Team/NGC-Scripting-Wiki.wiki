# [Constant](constants): [[integer]] CHANGED_TEXTURE = 0x10;
Prim texture parameters (shine/bump settings, repeats, flip, rotation, offset, or texture) have changed.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x10` (16) |
| Used with | [[changed]] |

## Caveats
* CHANGED_TEXTURE will not be raised if a texture is changed by script using functions like [[llSetTexture]] or [[llSetPrimitiveParams]]. This issue was corrected briefly in 2010 but the fix broke a widely-used vendor system, so the fix was reverted and the event is still not raised for script-driven texture changes as of late 2026.

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        if (change & CHANGED_TEXTURE) //note that it's & and not &&... it's bitwise!
        {
            llOwnerSay("The prims texture or texture attributes have changed.");
        }
    }
}
```

## See Also
### Functions
* [[llSetTexture]]
* [[llScaleTexture]]
* [[llOffsetTexture]]
* [[llRotateTexture]]
* [[llSetPrimitiveParams]] – [[PRIM_TEXTURE]]
* [[llSetLinkPrimitiveParams]] – [[PRIM_TEXTURE]]
### Events
* [[changed]]
### Constants
* [[CHANGED_COLOR]]
