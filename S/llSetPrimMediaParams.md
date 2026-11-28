# [Function](functions): [[integer]] llSetPrimMediaParams( [[integer]] face, [[list]] params );
Sets the media parameters specified by params on the designated face of the prim. Returns an integer STATUS_* flag detailing success or failure.

   * [[integer]] **face** – Face number (side) of the prim.
   * [[list]] **params** – A set of property-value pairs (in no particular order) specifying media parameters.

## Caveats
   * This function causes the script to sleep for 1 second.
* If prim-media is not already on this object, add it.
* Params not specified are unchanged, or if new media is added set to the default specified.
* Both width and height must be specified together to work, and they narrow the texture space while inversely widening the aperture.
   * width and height scaled larger than 1024pixels will require the texture backdrop to be resized to fit(see [Useful Snippets](https://wiki.secondlife.com/wiki/#Useful_Snippets))
      * if resized to fit, the resulting view will cut off scrolled content outside the bounds making it impossible to be viewed
* Face needs to be a single face. If you want the media on multiple faces (e. g. opposing sides of an object), you have to call the function multiple times with different face numbers. Bitwise AND for face numbers does not work.
* PRIM_MEDIA_FIRST_CLICK_INTERACT can be overridden by the viewer setting Me > Preferences > Sound & Media > Media first-interact. By default, it works on Worn HUDs, Owned Objects, Friend Objects, Group Objects, and Landowner Objects

## Notes
```LSL
//-- expand media textures greater than 1024 pixel in a direction to fit the media face
//-- does exactly what the "align" button does in the edit window (width/height are in pixels)
//-- original by Edelman Linden (or Kate Linden), tweaked by Void Singer
uExpandMediaTexture( integer vIntWidth, integer vIntHeight, integer vIntFace ){
    integer vIntTemp;
    vector  vSizScale;
    
    while (vIntWidth >> ++vIntTemp);
    vSizScale.x = vIntWidth / (float)(1 << vIntTemp);
    vIntTemp = 0;
    while (vIntHeight >> ++vIntTemp);
    vSizScale.y = vIntHeight / (float)(1 << vIntTemp);
    llSetPrimitiveParams( [PRIM_TEXTURE, vIntFace] +
                          llListReplaceList( llGetPrimitiveParams( [PRIM_TEXTURE, vIntFace] ),
                                             [vSizScale, ((vSizScale - <1.0, 1.0, 0.0>) / 2.0)],
                                             1,
                                             2 ) );
}
```

ref: [original source](https://wiki.secondlife.com/wiki/How_to_Align_a_Shared_Media_Texture_from_Linden_Script)

## See Also
### Functions
* [[llSetLinkMedia]]
   * [[llGetPrimMediaParams]]
   * [[llClearPrimMedia]]
### Articles
* [/Tricks](https://wiki.secondlife.com/wiki//Tricks)
