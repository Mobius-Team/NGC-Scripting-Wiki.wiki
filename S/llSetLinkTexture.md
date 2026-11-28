# [Function](functions): llSetLinkTexture( [[integer]] link, [[string]] texture, [[integer]] face );
Applies texture (UUID or inventory name) to face of the linked prim link.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[string]] **texture** – Name of a texture in the prim's inventory, or a UUID.
   * [[integer]] **face** – Face number or ALL_SIDES.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.

## Examples
### Example 1
Cover a link set in the texture "bark" (from the library)

```LSL
default
{
    touch_start(integer detected)
    {
        llSetLinkTexture(LINK_SET, "66bf4030-04f9-a808-43ab-b48b6aeb6456", ALL_SIDES);
    }
}
```

## Notes
### SetLinkTextureFast

This function doesn't have the 0.2 second delay. It's not very fast anyway though, but faster than **llSetLinkTexture**.

```LSL
SetLinkTextureFast(integer link, string texture, integer face)
{
    // Obtain the current texture parameters and replace the texture only.
    // If we are going to apply the texture to ALL_SIDES, we need
    // to adjust the returned parameters in a loop, so that each face
    // keeps its current repeats, offsets and rotation.
    list Params = llGetLinkPrimitiveParams(link, [PRIM_TEXTURE, face]);
    integer idx;
    face *= face > 0; // Make it zero if it was ALL_SIDES
    // This part is tricky. The list returned by llGLPP has a 4 element stride
    // (texture, repeats, offsets, angle). But as we modify it, we add two
    // elements to each, so the completed part of the list has 6 elements per
    // stride.
    integer NumSides = llGetListLength(Params) / 4; // At this point, 4 elements per stride
    for (idx = 0; idx < NumSides; ++idx)
    {
        // The part we've completed has 6 elements per stride, thus the *6.
        Params = llListReplaceList(Params, [PRIM_TEXTURE, face++, texture], idx*6, idx*6);
    }
    llSetLinkPrimitiveParamsFast(link, Params);
}
```

## See Also
### Functions
* [[llSetLinkAlpha]]
   * [[llSetLinkColor]]
   * [[llSetLinkPrimitiveParams]]
### Articles
* [Internal Textures](https://wiki.secondlife.com/wiki/Internal_Textures)
