# [Function](functions): [[integer]] llGetAttached();
Returns the integer attachment point (an ATTACH_* constant) that the object is attached to, or 0 if it is unattached or pending detachment.

## Examples
### Example 1
```LSL
default
{
    attach(key id)
    {
        if(id)//it's attached
        {
            if(llGetAttached() != ATTACH_LHAND)
            {
                llOwnerSay("Please attach me only to the left hand");
                llRequestPermissions(id, PERMISSION_ATTACH);
            }
        }
    }
    run_time_permissions(integer a)
    {
        if(a & PERMISSION_ATTACH)
            llDetachFromAvatar();
    }
}
```
### Example 2
This snippet will make a prim invisible when attached, but visible when rezzed unattached

```LSL
    on_rez(integer p)
    {
        // !llGetAttached() has the value 0 when attached, and 1 when unattached
        llSetAlpha( !llGetAttached(), ALL_SIDES);
    }
```

## See Also
### Functions
* [[llAttachToAvatar]]
   * [[llDetachFromAvatar]]
   * [[llGetAttachedList]]
   * [[llGetAttachedListFiltered]]
   * [[llGetObjectDetails]] – [OBJECT_ATTACHED_POINT](https://wiki.secondlife.com/wiki/OBJECT_ATTACHED_POINT)
### Events
* [attach](https://wiki.secondlife.com/wiki/attach)
