# [Function](functions): llSetRenderMaterial( [[string]] material, [[integer]] face );
Applies material (UUID or inventory name) to face of the prim. Note: This clears most PRIM_GLTF_* properties on the face except for repeats, offsets, and rotation.

   * [[string]] **material** – Name of a material in the prim's inventory, or a UUID.
   * [[integer]] **face** – Face number or ALL_SIDES.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.
* If **material** is provided as [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY), the [glTF Material](https://wiki.secondlife.com/wiki/PBR_Materials) is removed from **face**, reverting back to any underlying [Blinn-Phong](https://wiki.secondlife.com/wiki/PBR_Materials#Nomenclature_changes) materials.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // the first material alphabetically inside the same prim's inventory
        string material = llGetInventoryName(INVENTORY_MATERIAL, 0);

        // set it on all sides of the prim containing the script
        llSetRenderMaterial(material, ALL_SIDES);
    }
}
```

## See Also
### Functions
* [[llSetLinkRenderMaterial]] – [PRIM_RENDER_MATERIAL](https://wiki.secondlife.com/wiki/PRIM_RENDER_MATERIAL)
   * [[llGetRenderMaterial]]
   * [[llSetPrimitiveParams]]
   * [[llSetLinkPrimitiveParams]]
