# [Function](functions): llSetLinkRenderMaterial( [[integer]] link, [[string]] material, [[integer]] face );
Applies material (UUID or inventory name) to face of the linked prim link. Note: This clears most PRIM_GLTF_* properties on the face except for repeats, offsets, and rotation.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[string]] **material** – Name of a material in the prim's inventory, or a UUID.
   * [[integer]] **face** – Face number or ALL_SIDES.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.
* If **material** is provided as [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY), the [glTF Material](https://wiki.secondlife.com/wiki/PBR_Materials) is removed from **face**, reverting back to any underlying [Blinn-Phong](https://wiki.secondlife.com/wiki/PBR_Materials#Nomenclature_changes) materials.

## Examples
### Example 1
Cover a link set in the material my_material

```LSL
default
{
    touch_start(integer detected)
    {
        llSetLinkRenderMaterial(LINK_SET, my_material, ALL_SIDES);
    }
}
```

## See Also
### Functions
* [[llSetLinkAlpha]]
   * [[llSetLinkColor]]
   * [[llSetLinkPrimitiveParams]]
### Articles
* [Internal Materials](https://wiki.secondlife.com/wiki/Internal_Materials)
