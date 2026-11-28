# [Function](functions): llAttachToAvatar( [[integer]] attach_point );
Attaches the object to the avatar who has granted the PERMISSION_ATTACH permission. Takes the object into the user's inventory and attaches it at attach_point.

   * [[integer]] **attach_point** – ATTACH_* constant or integer value representing the target attachment point.

If **attach_point** is zero, then the object attaches to the attach point it was most recently attached to.

## Caveats
   * Requires the `PERMISSION_ATTACH` permission.
* Attach points can be occupied by multiple attachments.
   * This was not always the case, previously if **attach_point** was occupied, the existing object was detached and the new attachment took it's place. 
* Objects attached to the head (and any attachment position within the head) will not be visible in First Person view (aka [Mouselook](https://wiki.secondlife.com/wiki/Mouselook)) if "show attachments in mouselook" is disable.
* If **attach_point** is zero but the object was never previously attached, it defaults to the right hand (`ATTACH_RHAND`).
* If the object is already attached the function fails silently, regardless if the **attach_point** is a different [[attach point|llGetAttached]]. -- [SCR-137](https://wiki.secondlife.com/wiki/Template:Issues/SCR-137)

## Examples
### Example 1
```LSL
//-- rez object on ground, drop in this script, it will request permissions to attach,
//-- and then attach to the left hand if permission is granted. if permission is denied,
//-- then the script complains.
default
{
    state_entry()
    {
        llRequestPermissions( llGetOwner(), PERMISSION_ATTACH );
    }

    run_time_permissions( integer vBitPermissions )
    {
        if ( vBitPermissions & PERMISSION_ATTACH )     
            llAttachToAvatar( ATTACH_LHAND );     
        else     
            llOwnerSay( "Permission to attach denied" );
    }

    on_rez(integer rez)
    {
        if (!llGetAttached() )        //reset the script if it's not attached.
            llResetScript();      
    }

    attach(key id)
    {
        // The attach event is called on both attach and detach, but 'id' is only valid on attach
        if (id)
            llOwnerSay( "The object is attached to " + llKey2Name(id) );
        else 
            llOwnerSay( "The object is not attached");
    }
}
```

## See Also
### Functions
* [[llAttachToAvatarTemp]] – Attach an object to any avatar but only temporarily
   * [[llDetachFromAvatar]] – Detaches the object from the avatar
   * [[llGetAttached]] – Gets the attach point number (that the object is attached to)
### Events
* [attach](https://wiki.secondlife.com/wiki/attach)
