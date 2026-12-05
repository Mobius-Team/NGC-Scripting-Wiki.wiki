# [Event](events): attach( [[key]] avatar ){ ; }
Triggered whenever the object is attached to or detached from an avatar. Passes the UUID key of the avatar if attached, or [[NULL_KEY]] if detached.

* [[key]] **avatar** – UUID of the avatar the object is attached to, or [[NULL_KEY]] if detached.

### Triggered

1. When the object is attached to an avatar
   * From the ground
   * From inventory
   * When the avatar wearing the object logs in
1. When object is detached (**id** == )
   * Dropped to the ground
   * Derezzed to inventory
   * ~~When the avatar wearing the object logs out~~ *(does not occur with current versions, but scripters should anticipate the possibility)*

### Not Triggered

1. When the avatar wearing the object teleports
   * Use [[CHANGED_TELEPORT]] to detect when the avatar teleports
1. When the avatar wearing the object moves from one region to another
   * Use [[CHANGED_REGION]] to detect when the avatar changes region
1. When the attachment is detached after being attached with [[llAttachToAvatarTemp]].
   * There is no way to detect this at this moment.

## Caveats
* When detached to inventory, an object is only given limited time to execute its attach events. If these events are active when the script derezzes but have not completed, execution will finish when the object is next rezzed. <http://forums-archive.secondlife.com/54/8b/65518/1.html#post689314> If the script is busy handling a *different* event at detach time, an attach event with id=NULL_KEY can happen on the next rez, followed by one with the wearer's key. To verify a real detach, check that id == NULL_KEY *AND* llGetAttached() == 0.
* If the script is busy with a complex event handler before it is taken to inventory, the [event queue](https://wiki.secondlife.com/wiki/Category:LSL_Events) can overflow, leaving no room to capture new events. The queue is preserved, so attach and on_rez may not be triggered the next time the object is rezzed. To guard against this possibility, [[llGetAttached]] can be checked in other events.
* When detaching an object, [[llGetAttached]]() returns 0, but the same happens when dropping an object from an attachment point to the ground. No other indicative event is triggered in the latter case; in particular, the [[on_rez]] event is not triggered for attachment drops. If you need to distinguish a drop from a detach, a possible hack is to check [[llGetObjectPrimCount]]([[llGetKey]]()). If it's zero, it can be assumed that the object is being detached; otherwise, that it is being dropped.
* There is a bug when an attach event is in a script in a child prim.  When the object is attached, a detached event is first triggered, and then an attached event is triggered.  When the object is detached, no event is triggered.

## Examples
### Example 1
The following is a simplified example of the attach event. The variable id will be the key of the avatar the scripted object is attached to otherwise it will take on the value of . The conditional [if](https://wiki.secondlife.com/wiki/if) statement is used to determine the value of the variable id.

```LSL
default
{
    attach(key id)
    {
        if (id)     // is a valid key and not NULL_KEY
        {
            llSay(0, "I have been attached!");
        }
        else
        {
            llSay(0, "I have been detached!");
        }
    }
}
```

## Notes
### [[on_rez]] & [[attach]]

[[on_rez]] will be triggered prior to [[attach]] when attaching from inventory or during login.
