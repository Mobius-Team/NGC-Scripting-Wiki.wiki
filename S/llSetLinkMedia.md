# [Function](functions): [[integer]] llSetLinkMedia( [[integer]] link, [[integer]] face, [[list]] params );
Sets the media parameters specified by params on face of the linked prim link without a script delay. Returns an integer STATUS_* flag detailing success or failure.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[integer]] **face** – Face number (side) of the prim.
   * [[list]] **params** – A set of property-value pairs (in no particular order) specifying media parameters, or a PrimMediaParams dictionary.

## Caveats
* If prim media is not already on this object, it will be added.
* If prim media is newly added to this object, params not specified take their default value.
* If prim media is already on this object, params not specified are unchanged.
* About `[PRIM_MEDIA_WIDTH_PIXELS](https://wiki.secondlife.com/wiki/PRIM_MEDIA_WIDTH_PIXELS)` (**width**) and `[PRIM_MEDIA_HEIGHT_PIXELS](https://wiki.secondlife.com/wiki/PRIM_MEDIA_HEIGHT_PIXELS)` (**height**) ...
   * Both **width** and **height** must be specified for either to work. They narrow the texture space while inversely widening the aperture, i.e. smaller values "zoom in."
      * If **width** and **height** are not specified, the function assumes 1024 for each.
   * When `[PRIM_MEDIA_AUTO_SCALE](https://wiki.secondlife.com/wiki/PRIM_MEDIA_AUTO_SCALE)` is `[TRUE](https://wiki.secondlife.com/wiki/TRUE)`, any value for **width** and **height** that is not precisely 2*n* where 0 ≤ *n* \< 12 will be "rounded up" to the next value, i.e. setting `[PRIM_MEDIA_WIDTH_PIXELS](https://wiki.secondlife.com/wiki/PRIM_MEDIA_WIDTH_PIXELS)` to 257 has the same effect as setting it to 512. Any value outside the range of [0, 2048] will cause the function to shout a message to `[DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL)` and fail. Using 0 (zero) results in the default value being used, which is 1024.
   * ~~It might be helpful to think of **width** and **height** as setting your "screen size." If the media is smaller than this "screen," there will be empty space below and/or to the right of the media. If the media is larger than this "screen," scroll bars will be made visible. Re-scaling the prim without altering the face's *Horizontal scale,* *Vertical scale,* *Horizontal offset,* and *Vertical offset* will only distort (stretch/compress) the media.~~*Pending review. - NM*
* **width** and **height** scaled larger than 1024 pixels will require the texture backdrop to be resized to fit. (See [Useful Snippets](https://wiki.secondlife.com/wiki/#Useful_Snippets))
   * If resized to fit, the resulting view will cut off scrolled content outside the bounds making it impossible to be viewed.

## Notes
```LSL
//-- expand media textures greater than 1024 pixel in a direction to fit the media face
//-- does exactly what the "align" button does in the edit window
//-- original by Edelman Linden (or Kate Linden), tweaked by Void Singer
uExpandMediaTexture( integer vIntWidth, integer vIntHeight, integer vIntFace ){
    integer vIntTemp;
    vector  vSizScale;

    while (vIntWidth >> ++vIntTemp);
    vSizScale.x = vIntWidth / (float)(1 << vIntTemp);
    vIntTemp = 0;
    while (vIntHeight >> ++vIntTemp);
    vSizScale.y = vIntHeight / (float)(1 << vIntTemp);
    llSetLinkPrimitiveParamsFast( LINK_THIS,
                                  [PRIM_TEXTURE, vIntFace] +
                                  llListReplaceList( llGetLinkPrimitiveParams(LINK_THIS, [PRIM_TEXTURE, vIntFace] ),
                                                    [vSizScale, ((vSizScale - <1.0, 1.0, 0.0>) / 2.0)],
                                                    1,
                                                    2 ) );
}
```

## See Also
### Functions
* [[llSetPrimMediaParams]]
   * [[llGetLinkMedia]]
   * [[llClearLinkMedia]]
### Articles
* [User:Kelly Linden/lsl hacks](https://wiki.secondlife.com/wiki/User:Kelly_Linden/lsl_hacks)
