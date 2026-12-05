# [Constant](constants): [[integer]] ALL_SIDES = -1;
Selects all sides of an object in an applicable function.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `-1` |
| Used with | [[llClearLinkMedia]], [[llClearPrimMedia]], [[llGetAlpha]], [[llGetColor]], [[llGetLinkMedia]], [[llGetPrimMediaParams]], [[llGetRenderMaterial]], [[llGetTexture]], [[llGetTextureOffset]], [[llGetTextureRot]], [[llGetTextureScale]], [[llIsLinkGLTFMaterial]], [[llOffsetTexture]], [[llRotateTexture]], [[llScaleTexture]], [[llSetAlpha]], [[llSetColor]], [[llSetLinkAlpha]], [[llSetLinkColor]], [[llSetLinkGLTFOverrides]], [[llSetLinkMedia]], [[llSetLinkRenderMaterial]], [[llSetLinkTexture]], [[llSetLinkTextureAnim]], [[llSetPrimMediaParams]], [[llSetRenderMaterial]], [[llSetTexture]], [[llSetTextureAnim]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        string texture = llGetInventoryName(INVENTORY_TEXTURE, 0);
        llSetTexture(texture, ALL_SIDES);
    }
}
```

## See Also
### Functions
* [[llGetAlpha]]
* [[llGetColor]]
* [[llGetNumberOfSides]]
* [[llGetPrimitiveParams]]
* [[llGetTexture]]
* [[llGetTextureOffset]]
* [[llGetTextureRot]]
* [[llGetTextureScale]]
* [[llOffsetTexture]]
* [[llRotateTexture]]
* [[llScaleTexture]]
* [[llSetAlpha]]
* [[llSetColor]]
* [[llSetLinkAlpha]]
* [[llSetLinkColor]]
* [[llSetLinkPrimitiveParams]]
* [[llSetLinkTexture]]
* [[llSetPrimitiveParams]]
* [[llSetTexture]]
* [[llSetTextureAnim]]
