# [Function](functions): [[list]] llGetAnimationList( [[key]] avatar );
Returns a list of keys (UUIDs) representing all active animations currently playing on the specified avatar.

   * [[key]] **avatar** – UUID of the avatar in the same region.

## Caveats
* There is no internal mechanism to get the name of the animations playing.
* Standard animations can be started and stopped by scripts, so the list returned may not accurately reflect the avatar's state. Use [[llGetAgentInfo]] and [[llGetAnimation]] when this matters.
* [Some motions are local to the viewer](https://wiki.secondlife.com/wiki/Internal_Animations#Viewer-generated_motions) and cannot be detected by scripts.
* [Animations that are triggered by other animations are local to the viewer](https://wiki.secondlife.com/wiki/Internal_Animations#User-playable_animations) and cannot be detected by scripts.

## Examples
### Example 1
This example is a bit involved but there aren't many applications for this function.

```LSL
//Simple Animation Override for Walk
key old_anim = "6ed24bd8-91aa-4b12-ccc7-c97c857ab4e0";
string new_anim="yoga_float";
integer status;
list check;
key owner;

default
{
    state_entry()
    {
        owner = llGetOwner();
        llRequestPermissions(owner, PERMISSION_TRIGGER_ANIMATION);
        check = [old_anim];
    }
    
    run_time_permissions(integer p)
    {
        if(p & PERMISSION_TRIGGER_ANIMATION)
        {
            llSetTimerEvent(0.2);
        }
    }

    timer()
    {
        if(llGetAgentInfo(owner) & AGENT_WALKING)
        {
            list anims = llGetAnimationList(owner);
            if(~llListFindList(anims, check))
            {
                status = 1;
                llStartAnimation(new_anim);
                llStopAnimation(old_anim);
            }
        }
        else if(status)
        {
            llStopAnimation(new_anim);
            status = 0;
        }
    }

    on_rez(integer p)
    {
        llResetScript();
    }
}
```

## See Also
### Functions
* [[llGetAgentInfo]] – Gets the avatar info
   * [[llGetAnimation]] – Get the avatar's base animation state
   * [[llStartAnimation]] – Start an animation on an avatar
   * [[llStopAnimation]] – Stop an animation playing on an avatar
