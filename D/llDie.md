# [Function](functions): llDie();
Deletes the entire object containing the script (the object does not go to inventory). Use [[llBreakLink]] first to delete only a single prim.

If called in any prim in the link set the result will be the deletion of the entire object.To remove a single prim from an object, use [[llBreakLink]] first.

## Caveats
* The script may not stop executing immediately after this function is called (SVC-7421).
* After this function is called, there is no way to undo the deletion of the object.
* Has no effect if called from within an attachment; there is no way to delete an attachment.
   * To detach an object from the avatar, call [[llDetachFromAvatar]].
   * [[Detaching|llDetachFromAvatar]] a [[temporary attachment|llAttachToAvatarTemp]] will cause the attachment to be deleted.

## Notes
[[llRemoveInventory]] of [[llGetScriptName]] deletes just the calling script, rather than all of the objects that the calling script contains. For instance, you can write a script that chats a little when dragged onto an object from inventory and then politely disappears itself, such as:

```LSL
// http://wiki.secondlife.com/wiki/llDie
default
{
    state_entry()
    {
        llOwnerSay("llGetRegionTimeDilation()");
        llOwnerSay((string) llGetRegionTimeDilation());
        llRemoveInventory(llGetScriptName());
    }
}
```

## See Also
### Functions
* [[llDetachFromAvatar]]
   * [[llBreakLink]]
### Articles
* Attachment
