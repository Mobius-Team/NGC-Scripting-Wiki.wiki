# [Function](functions): [[integer]] llSetGroundTexture( [[list]] changes );
Changes the painted terrain textures on the region based on changes. The script owner must have estate management rights. Returns an integer status.

   * [[list]] **changes** – A list of terrain detail properties and values to change.

## Caveats
* This function must be executed from a script in an object owned by the region owner or an estate manager.
* This function is throttled at 4 calls every 2 minutes.
* Always returns 0
* PBR terrain is all or nothing. Mixing normal terrain textures with PBR textures will cause the PBR textures to appear gray.

## See Also
### Functions
* [[llModifyLand]] – Modifies terrain contours.
