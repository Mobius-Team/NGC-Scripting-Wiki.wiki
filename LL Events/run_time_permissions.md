# [Event](events): run_time_permissions( [[integer]] perm ){ ; }
Triggered when an agent grants or denies runtime permissions requested by [[llRequestPermissions]]. Passes the active integer permissions bitfield perm (returns 0 if no permissions are currently granted).

* [[integer]] **perm** – Bitfield of currently granted permissions (PERMISSION_* flags).

## Examples
### Example 1
### Plays an animation

```LSL
default
{
    state_entry()
    {
        llRequestPermissions(llGetOwner(), PERMISSION_TRIGGER_ANIMATION);
    }
    run_time_permissions(integer perm)
    {
        if(PERMISSION_TRIGGER_ANIMATION & perm)
        {
            llStartAnimation("nyanya");
        }
    }
}
```

## Notes
The argument **perm** is the bit combination of all permissions granted when this event is triggered. To determine if an exact permission is granted you will need to perform a bitwise AND comparison between **perm** and the permission constant you are looking for. The example above demonstrates this. Perm will be 0 if the user has refused to grant any permissions.
