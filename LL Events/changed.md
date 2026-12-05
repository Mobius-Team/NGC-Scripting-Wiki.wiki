# [Event](events): changed( [[integer]] changes ){ ; }
Triggered when various properties of the object change. The parameter changes is a bitfield of CHANGED_* flags.

* [[integer]] **changes** – A bitfield of CHANGED_* flags representing what changed.

## Caveats
* This [event](https://wiki.secondlife.com/wiki/event) will trigger in any [script](https://wiki.secondlife.com/wiki/script) using it (in its current running [state](https://wiki.secondlife.com/wiki/state)) whether the script be in a [child](https://wiki.secondlife.com/wiki/child_prim) or [root prim](https://wiki.secondlife.com/wiki/root_prim) of a [link_set](https://wiki.secondlife.com/wiki/link_set), e. g., a changed event in a script in the wheel (child prim) of a car will trigger when any avatar sits on or stands from the seat (root prim) of that car.
* `CHANGED_SCALE` will fire when the scale of at least one prim in the linked object has changed. Only the root prim will receive this event.

## Examples
### Example 1
```LSL
default
{
    changed(integer change)
    {
        // note that it's & and not &&... it's bitwise!
        if (change & CHANGED_INVENTORY)         
        {
            llOwnerSay("The inventory has changed.");
        }
        if (change & CHANGED_COLOR) 
        {
            llOwnerSay("The color or alpha changed.");
        }
        if (change & CHANGED_SHAPE) 
        {
            llOwnerSay("The prims shape has changed.");
        }
        if (change & CHANGED_SCALE) 
        {
            llOwnerSay("The prims size has changed.");
        }
        if (change & CHANGED_TEXTURE) 
        {
            llOwnerSay("The prims texture or texture attributes have changed.");
        }
        if (change & CHANGED_LINK) 
        {
            llOwnerSay("The number of links have changed.");
        }
        if (change & CHANGED_ALLOWED_DROP) 
        {
            llOwnerSay("The inventory has changed as a result of a user without mod permissions "+
                       "dropping an item on the prim and it being allowed by the script.");
        }
        if (change & CHANGED_OWNER) 
        {
            llOwnerSay("The owner of the object has changed.");
        }
        if (change & CHANGED_REGION) 
        {
            llOwnerSay("The region the object is in has changed.");
        }
        if (change & CHANGED_TELEPORT) 
        {
            llOwnerSay("The object has been teleported while attached.");
        }
        if (change & CHANGED_REGION_START) 
        {
            llOwnerSay("The regions has just restarted.");
        }
    }
}
```
### Example 2
For the same action to be called for multiple changes we can use the following syntax:

```LSL
default
{
    changed(integer change)
    {
        if(change & (CHANGED_OWNER | CHANGED_INVENTORY)) // Either of the changes will return true.
            llResetScript();
    }
}
```

## Notes
* Always test the value of **change** for the specific `CHANGED_*` flags you are interested in, unless you want your script to act upon any change that can cause a changed event to trigger.
   * New `CHANGED_*` flags, bugs and bug fixes could conceivably be added by LL at any time. Scripts should be written under the assumption that they will receive *changed* events not expected at the time or place of writing. For future proof scripts, use bitwise conditions as in the examples.
* See [[llGetOwner]] for a full discussion on 
```LSL
(change & CHANGED_OWNER)
```

* [[CHANGED_INVENTORY]] will also trigger when inventory permissions are changed, a new feature request for a [CHANGED_PERMISSIONS](https://wiki.secondlife.com/wiki/CHANGED_PERMISSIONS) flag to trigger when the object permissions are changed can be voted for at SCR-411 (Remember, as of 2024, this may be an archived vote.)
* If leaving a [state](https://wiki.secondlife.com/wiki/state) from within a [[changed]] event that registers a change just before the [state](https://wiki.secondlife.com/wiki/state) change, on return to that state, the changed event will trigger. For example —

```LSL
default
{
    changed(integer change)
    {
        if(change & CHANGED_LINK)
        {
            integer links = 0;
            if(llGetObjectPrimCount(llGetKey()) < (links = llGetNumberOfPrims()))
            {
                llUnSit(llGetLinkKey(links));
                state whatever;
            }
            else
            llOwnerSay("Some kind of linking or unlinking has changed me but, I am not being sat on.");
            // This will be chatted after returning to the default state.
        }
    }
}
state whatever
{
    state_entry()
    {
        llSetTimerEvent(10.0);
    }
    timer()
    {
        state default;
    }
}
```
