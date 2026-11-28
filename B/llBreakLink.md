# [Function](functions): llBreakLink( [[integer]] link );
Delinks the prim specified by the link number link. Requires the PERMISSION_CHANGE_LINKS runtime permission.

   * [[integer]] **link** – The link number (0: unlinked, 1: root prim, >1: child prims and seated avatars) to delink.

## Caveats
   * Requires the `PERMISSION_CHANGE_LINKS` permission.
* This function removes sitting [avatars](https://wiki.secondlife.com/wiki/Avatar) from the [object](https://wiki.secondlife.com/wiki/Object), even if not sitting on the unlinked prim.
* This function silently fails if the link number refers to a seated avatar. Use [[llUnSit]] instead
* This function silently fails if called from a [script](https://wiki.secondlife.com/wiki/Script) inside an [attachment](https://wiki.secondlife.com/wiki/Attachment).
* This function fails if the [owner](https://wiki.secondlife.com/wiki/Owner) does not have edit permissions on the object containing the script, the system message "*Delink failed because you do not have edit permission*" is received by the owner.
* A prim with [PERMISSION_CHANGE_LINKS](https://wiki.secondlife.com/wiki/PERMISSION_CHANGE_LINKS) can delink any prim in the linked object set even itself or the root
* The only [LINK_*](https://wiki.secondlife.com/wiki/Category:LSL_Link) flag that **link** currently supports is [LINK_ROOT](https://wiki.secondlife.com/wiki/LINK_ROOT). [SVC-3510](https://wiki.secondlife.com/wiki/#SVC-3510)
   * Use [[llGetLinkNumber]]() as the parameter to unlink the script's prim, not [LINK_THIS](https://wiki.secondlife.com/wiki/LINK_THIS).
   * Use [[llBreakAllLinks]]() instead of using [LINK_SET](https://wiki.secondlife.com/wiki/LINK_SET), [LINK_ALL_CHILDREN](https://wiki.secondlife.com/wiki/LINK_ALL_CHILDREN), or [LINK_ALL_OTHERS](https://wiki.secondlife.com/wiki/LINK_ALL_OTHERS) as the parameter for [[llBreakLink]].

## Examples
### Example 1
```LSL
//-- requests permission to change links, then breaks the link
//-- between the prim and the rest of the object, on touch.
default
{
    touch_start(integer vIntTouched)
    {
        llRequestPermissions(llGetOwner(), PERMISSION_CHANGE_LINKS);
    }
 
    run_time_permissions(integer perm)
    {
        if (perm & PERMISSION_CHANGE_LINKS)
        {
            llBreakLink(llGetLinkNumber());
        }
    }
}
```

## See Also
### Functions
* [[llBreakAllLinks]] – Break all links
   * [[llCreateLink]] – Link to another object
### Events
* [changed](https://wiki.secondlife.com/wiki/changed) – [CHANGED_LINK](https://wiki.secondlife.com/wiki/CHANGED_LINK)
