# [Function](functions): osForceAttachToAvatar( [[integer]] attachmentPoint );
Works exactly like llAttachToAvatar() except that PERMISSION_ATTACH is not required.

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
| Threat Level | High |
| Permissions | `${OSSL\|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osForceAttachToAvatar Script Example (XEngine)
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osForceAttachToAvatar attach this object to your avatar's left hand.");
    }

    touch_start(integer number)
    {
        if (!llGetAttached())
        {
            osForceAttachToAvatar(ATTACH_LHAND);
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
// osForceAttachToAvatar Script Example (YEngine)
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osForceAttachToAvatar attach this object to your avatar's left hand.");
    }

    touch_start(integer number)
    {
        if (!llGetAttached())
        {
            osForceAttachToAvatar(ATTACH_LHAND);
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
This function was added in 0.7.4-post-fixes.

See [Attachment Points](http://wiki.secondlife.com/wiki/Template:LSL_Constants_Attachment) for the complete list of LSL Attachment Points Constants.

## See Also
### Functions
   * [[osForceAttachToAvatarFromInventory]]
   * [[osForceAttachToOtherAvatarFromInventory]]
   * [[osForceDetachFromAvatar]]
   * [[osForceDropAttachment]]
   * [[osForceDropAttachmentAt]]
   * [[osDropAttachment]]
   * [[osDropAttachmentAt]]

---
