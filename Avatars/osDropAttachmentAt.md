# [Function](functions): osDropAttachmentAt( [[vector]] pos, [[rotation]] rot );
Requires script to be granted [PERMISSION_ATTACH](http://opensimulator.org/wiki/PERMISSION_ATTACH), drops an attachment at position **pos** with rotation **rot**

### See Also

* [[osForceAttachToAvatar]]
* [[osForceAttachToAvatarFromInventory]]
* [[osForceAttachToOtherAvatarFromInventory]]
* [[osForceDetachFromAvatar]]
* [[osForceDropAttachment]]
* [[osForceDropAttachmentAt]]
* [[osDropAttachment]]
* [[osDropAttachmentAt]]

|  |  |
| :---: | :---- |
| Threat Level | Moderate |
| Permissions | `${OSSL\|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osDropAttachmentAt Script Example (XEngine)
// Author: djphil
//

vector pos;
rotation rot;
 
default
{
    state_entry()
    {
        pos = llGetPos();
        rot = llGetRot();

        llSay(PUBLIC_CHANNEL, "Touch to see llAttachToAvatar attach this object to your avatar's left hand.");
        llSay(PUBLIC_CHANNEL, "Touch it again to see osDropAttachmentAt drop this object to its original position and rotation.");
        llSay(PUBLIC_CHANNEL, "The posistion is " + (string)pos + " and the rotation is " + (string)rot);
    }

    touch_start(integer number)
    {
        if (!llGetAttached())
        {
            llRequestPermissions(llGetOwner(), PERMISSION_ATTACH);
        }

        else if (llGetAttached())
        {
            osDropAttachmentAt(pos, rot);
        }
    }

    run_time_permissions(integer perm)
    {
        if (perm & PERMISSION_ATTACH)     
        {
            llAttachToAvatar(ATTACH_LHAND); 
        }

        else
        {
            llOwnerSay("Permission to attach denied");
        }
    }
 
    // The attach event is called on both attach and detach.
    attach(key id)
    {
        // Test if is a valid key and not NULL_KEY ('id' is only valid on attach)
        if (id && id != NULL_KEY)
        {
            llOwnerSay("The object is attached to " + llKey2Name(id));
        }

        else 
        {
            llOwnerSay("The object is not attached!");
        }
    }

    on_rez(integer param)
    {
        // Reset the script if it's not attached.
        if (!llGetAttached())        
        {
            llResetScript();
        }
    }
}
```
### Example 2
** For YEngine: **

```LSL
//
// osDropAttachmentAt Script Example (YEngine)
// Author: djphil
//

vector pos;
rotation rot;
 
default
{
    state_entry()
    {
        pos = llGetPos();
        rot = llGetRot();

        llSay(PUBLIC_CHANNEL, "Touch to see llAttachToAvatar attach this object to your avatar's left hand.");
        llSay(PUBLIC_CHANNEL, "Touch it again to see osDropAttachmentAt drop this object to its original position and rotation.");
        llSay(PUBLIC_CHANNEL, "The posistion is " + (string)pos + " and the rotation is " + (string)rot);
    }

    touch_start(integer number)
    {
        if (!llGetAttached())
        {
            llRequestPermissions(llGetOwner(), PERMISSION_ATTACH);
        }

        else if (llGetAttached())
        {
            osDropAttachmentAt(pos, rot);
        }
    }

    run_time_permissions(integer perm)
    {
        if (perm & PERMISSION_ATTACH)     
        {
            llAttachToAvatar(ATTACH_LHAND); 
        }

        else
        {
            llOwnerSay("Permission to attach denied");
        }
    }
 
    // The attach event is called on both attach and detach.
    attach(key id)
    {
        // Test if is a valid key ('id' is only valid on attach)
        if (id)
        {
            llOwnerSay("The object is attached to " + llKey2Name(id));
        }

        else 
        {
            llOwnerSay("The object is not attached!");
        }
    }

    on_rez(integer param)
    {
        // Reset the script if it's not attached.
        if (!llGetAttached())        
        {
            llResetScript();
        }
    }
}
```

## Notes
This function was added in 0.7.5-post-fixes.

See [Attachment Points](http://wiki.secondlife.com/wiki/Template:LSL_Constants_Attachment) for the complete list of LSL Attachment Points Constants.

## See Also
### Functions
   * [[osForceAttachToAvatar]]
   * [[osForceAttachToAvatarFromInventory]]
   * [[osForceAttachToOtherAvatarFromInventory]]
   * [[osForceDetachFromAvatar]]
   * [[osForceDropAttachment]]
   * [[osForceDropAttachmentAt]]
   * [[osDropAttachment]]

---
