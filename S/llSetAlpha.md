# [Function](functions): llSetAlpha( [[float]] alpha, [[integer]] face );
Sets the diffuse texture alpha (opacity) of face. If face is ALL_SIDES, applies to all faces. Values are clamped between 0.1 and 1.0 (where 1.0 is fully opaque).

   * [[float]] **alpha** – Transparency value to set, from 0.0 (clear) to 1.0 (solid; clamped to a minimum of 0.1).
   * [[integer]] **face** – Face number or ALL_SIDES.

## Caveats
* llSetAlpha will have no visible effect on faces with a PBR material. To work on faces both with and without a PBR material, use one of these snippets:
   * invisible 
```LSL
if (llIsLinkGLTFMaterial(LINK_THIS, ALL_SIDES)) {
    llSetLinkGLTFOverrides(LINK_THIS, ALL_SIDES, [OVERRIDE_GLTF_BASE_ALPHA_MODE, PRIM_GLTF_ALPHA_MODE_BLEND, OVERRIDE_GLTF_BASE_ALPHA, 0.0]);
} else {
    llSetAlpha(0.0, ALL_SIDES);
}
```

   * visible 
```LSL
if (llIsLinkGLTFMaterial(LINK_THIS, ALL_SIDES)) {
    llSetLinkGLTFOverrides(LINK_THIS, ALL_SIDES, [OVERRIDE_GLTF_BASE_ALPHA_MODE, "", OVERRIDE_GLTF_BASE_ALPHA, ""]);
} else {
    llSetAlpha(1.0, ALL_SIDES);
}
```

## Examples
### Example 1
```LSL
float cloakSpeed = 0.1;

default
{
    touch_end(integer total_number)
    {
        float alpha = 1.0;
        while(alpha > 0.0)
        {
            alpha -= 0.1;
            llSetAlpha(alpha, ALL_SIDES);
            llSleep(cloakSpeed);
        }
        state cloaked;
    }
}

state cloaked
{
    touch_end(integer total_number)
    {
        float alpha;
        while (alpha < 1.0)
        {
            alpha += 0.1;
            llSetAlpha(alpha, ALL_SIDES);
            llSleep(cloakSpeed);
        }
        state default;
    }
}
```

## Notes
In practical terms, "alpha" means "transparency" or "visibility".

To be clear, llSetAlpha will only affect the prim that the script it is in. It will not affect any linked prims. To set the alpha state for those, use [[llSetLinkAlpha]]

## See Also
### Functions
* [[llGetAlpha]] – Gets the prim's alpha
   * [[llGetColor]] – Gets the prim's color
   * [[llSetColor]] – Sets the prim's color
   * [[llSetLinkColor]] – Sets link's color
   * [[llSetLinkAlpha]] – Sets link's alpha
   * [PRIM_COLOR](https://wiki.secondlife.com/wiki/PRIM_COLOR) – The equivilant parameter for [[llSetPrimitiveParams]]
   * [PRIM_GLTF_BASE_COLOR](https://wiki.secondlife.com/wiki/PRIM_GLTF_BASE_COLOR) – The equivilant PBR parameter for [[llSetPrimitiveParams]]
### Events
* [changed](https://wiki.secondlife.com/wiki/changed) – [CHANGED_COLOR](https://wiki.secondlife.com/wiki/CHANGED_COLOR)
