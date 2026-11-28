# [Function](functions): llDetachFromAvatar();
Detaches the object containing the script from the avatar. Requires the PERMISSION_ATTACH runtime permission (automatically granted to attached objects). Note that the detached object is completely removed from the region and not dropped on the ground.

The detached object is no longer present in the sim. There is no lsl equivilent of the "Drop" command that moves an attachment onto the ground. Use [[llRezObject]] if you need similar behavior

## Caveats
   * Requires the `PERMISSION_ATTACH` permission.
* Only works in the root prim of the attachment; calling it from a script in a child prim will cause it to fail silently.
* If the attachment was attached using [[llAttachToAvatarTemp]], the [attach](https://wiki.secondlife.com/wiki/attach)() [event](https://wiki.secondlife.com/wiki/event) will *not* be called because the object will be destroyed before the event gets processed.

## Examples
### Example 1
```LSL
default
{
    attach(key AvatarKey)
    {//give instructions for use and prevent item from being attached to avatar
        if(AvatarKey)
        {//event is called on both attach and detatch, but Key is only valid on attach
            llOwnerSay ("
            We hope you will enjoy your purchase, 
            but if you really want to use this item properly, you should: 
            1) drag it from your inventory to the ground 
            2) Right click on it and select \"open\"
            3) copy its contents to inventory.");

            llRequestPermissions(AvatarKey, PERMISSION_ATTACH );
        }
    }
    run_time_permissions(integer perm)
    {
        if(perm & PERMISSION_ATTACH)
        {
            llDetachFromAvatar( );
        }
    }
}
```

## Notes
There is no way to delete an attachment with a script or to drop it to the ground.

## See Also
### Functions
* [[llAttachToAvatar]]
   * [[llGetAttached]]
### Events
* [attach](https://wiki.secondlife.com/wiki/attach)
