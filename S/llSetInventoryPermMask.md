# [Function](functions): llSetInventoryPermMask( [[string]] item, [[integer]] group, [[integer]] flags );
![God](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/God.png)
Sets the specified item's permission flags for the specified group.

   * [[string]] **item** – Name of the item in the prim's inventory.
   * [[integer]] **group** – MASK_* group (e.g., MASK_BASE, MASK_OWNER, MASK_GROUP, MASK_EVERYONE, or MASK_NEXT) to set.
   * [[integer]] **flags** – Bitfield of permissions (PERM_* flags) to set.

## Caveats
   * This function requires god mode and cannot be used by normal scripts.

## See Also
### Functions
* [[llGetInventoryPermMask]]
