# [Function](functions): [[integer]] llIsLinkGLTFMaterial( [[integer]] link, [[integer]] face );
Checks the specified face on the linked prim link. Returns TRUE if the face material is a PBR render material, or FALSE if it uses Blinn-Phong diffuse textures.

   * [[integer]] **link** – Link number (or LINK_* flag) of the prim to inspect.
   * [[integer]] **face** – Face number (or ALL_SIDES) of the prim to inspect.

## Caveats
* Returns [FALSE](https://wiki.secondlife.com/wiki/FALSE) if link does not exist or refers to a multi-link target (such as [LINK_SET](https://wiki.secondlife.com/wiki/LINK_SET)).
* Returns [FALSE](https://wiki.secondlife.com/wiki/FALSE) if face does not exist.

## Examples
### Example 1
```LSL
//Tells (on chat) if the materials are PBR
default
{
    state_entry()
    {
        integer link = LINK_THIS;
        integer i;
        for(; i < llGetLinkNumberOfSides(link); ++i)
        {
            string message = "Side " + (string)i + " material is ";
            if (llIsLinkGLTFMaterial(link, i))
                message += "glTF/PBR";
            else
                message += "Blinn-Phong";
            llSay(0, message);
        }

        if (llIsLinkGLTFMaterial(link, ALL_SIDES))
            llSay(0, "All sides are PBR.");
        else
            llSay(0, "Some sides are Blinn-Phong (not PBR).");
    }
}
```

## See Also
### Functions
* [[llGetNumberOfSides]] – Gets the number of faces on the prim
