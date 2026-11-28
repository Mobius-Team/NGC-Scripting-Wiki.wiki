# [Function](functions): llSetTexture( [[string]] texture, [[integer]] face );
Applies the Blinn-Phong diffuse texture to face of the prim.

   * [[string]] **texture** – Name of a texture in the prim's inventory, or a UUID.
   * [[integer]] **face** – Face number or ALL_SIDES.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.
* [Inspect](https://wiki.secondlife.com/wiki/Inspect) does not show texture information (like [[creator|llGetInventoryCreator]])

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // the first texture alphabetically inside the same prim's inventory
        string texture = llGetInventoryName(INVENTORY_TEXTURE, 0);

        // set it on all sides of the prim containing the script
        llSetTexture(texture, ALL_SIDES);
    }
}
```

## See Also
### Functions
* [[llSetLinkTexture]]
   * [[llGetTexture]]
   * [[llSetPrimitiveParams]]
   * [[llSetLinkPrimitiveParams]]
### Articles
* [Internal Textures](https://wiki.secondlife.com/wiki/Internal_Textures)
