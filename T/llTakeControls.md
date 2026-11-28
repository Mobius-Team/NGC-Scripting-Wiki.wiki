# [Function](functions): llTakeControls( [[integer]] controls, [[integer]] accept, [[integer]] pass_on );
Intercepts inputs (keyboard/mouse clicks) from the agent, specifically those specified by controls. The boolean accept determines if events are generated, and pass_on determines if inputs also perform their default functions. Requires the PERMISSION_TAKE_CONTROLS runtime permission.

   * [[integer]] **controls** – Bitfield of CONTROL_* flags to intercept.
   * [[integer]] **accept** – Boolean. Determines whether control events are generated to trigger script handlers.
   * [[integer]] **pass_on** – Boolean. If TRUE, the keys also perform their default functions; if FALSE, default actions are suppressed.

If **accept** is [FALSE](https://wiki.secondlife.com/wiki/FALSE) and **pass_on** is [FALSE](https://wiki.secondlife.com/wiki/FALSE), the behavior is not intuitive.  In this case, the complement of the specified controls do not generate events and do not perform their normal functions. They are effectively disabled.  Certain control bits (e.g. CONTROL_ROT_LEFT) are also disabled when specified, in this case.

If **accept** is [FALSE](https://wiki.secondlife.com/wiki/FALSE) and **pass_on** is [TRUE](https://wiki.secondlife.com/wiki/TRUE), then the specified controls do not generate events but perform their normal functions.

If **accept** is [TRUE](https://wiki.secondlife.com/wiki/TRUE) and **pass_on** is [FALSE](https://wiki.secondlife.com/wiki/FALSE), then the specified controls generate events but do not perform their normal functions.

If **accept** is [TRUE](https://wiki.secondlife.com/wiki/TRUE) and **pass_on** is [TRUE](https://wiki.secondlife.com/wiki/TRUE), then the specified controls generate events and perform their normal functions.

## Caveats
   * Requires the `PERMISSION_TAKE_CONTROLS` permission.
* There appears to be no penalty for using **accept** = TRUE, **pass_on** = TRUE when there is no [control](https://wiki.secondlife.com/wiki/control) event in the script (such as is used in AO's to ensure they work on no-script land)
   * There is a bug in some permissions that prevents left clicks from working in mouselook if they are set to **accept** = FALSE, **pass_on** = TRUE
* If you sit/are sitting on the object that has taken your controls using **accept** = [TRUE](https://wiki.secondlife.com/wiki/TRUE) and **pass_on** = [TRUE](https://wiki.secondlife.com/wiki/TRUE), then [CONTROL_FWD](https://wiki.secondlife.com/wiki/CONTROL_FWD), [CONTROL_BACK](https://wiki.secondlife.com/wiki/CONTROL_BACK), [CONTROL_ROT_LEFT](https://wiki.secondlife.com/wiki/CONTROL_ROT_LEFT), and [CONTROL_ROT_RIGHT](https://wiki.secondlife.com/wiki/CONTROL_ROT_RIGHT) will never generate events; instead these controls will only perform their normal functions.
* if the undocumented controls 0x02000000 or 0x04000000 are taken with **pass_on** = FALSE, then [[llGetAnimation]] will never be "Turning Left" or "Turning Right", respectively, and those animations set by [[llSetAnimationOverride]] will never play
   * all control flags documented in [libopenmetaverse](https://github.com/openmetaversefoundation/libopenmetaverse/blob/master/OpenMetaverse/AgentManagerMovement.cs#L42) [secondlife viewer](https://github.com/secondlife/viewer/blob/c7053a6928fd5eafdc935453742e92951ae4e0c1/indra/llcommon/indra_constants.h#L255)
* If your viewer's 'Single click on land' setting is set to 'Move to clicked point', then CONTROL_LBUTTON might not be sent to the server when taken by llTakeControls().

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llRequestPermissions(llGetOwner(), PERMISSION_TAKE_CONTROLS);
    }
    run_time_permissions(integer perm)
    {
        if(PERMISSION_TAKE_CONTROLS & perm)
        {
            llTakeControls(
                            CONTROL_FWD |
                            CONTROL_BACK |
                            CONTROL_LEFT |
                            CONTROL_RIGHT |
                            CONTROL_ROT_LEFT |
                            CONTROL_ROT_RIGHT |
                            CONTROL_UP |
                            CONTROL_DOWN |
                            CONTROL_LBUTTON |
                            CONTROL_ML_LBUTTON ,
                            TRUE, TRUE);
                           
        }
    }
    control(key id, integer level, integer edge)
    {
        integer start = level & edge;
        integer end = ~level & edge;
        integer held = level & ~edge;
        integer untouched = ~(level | edge);
        llOwnerSay(llList2CSV([level, edge, start, end, held, untouched]));
    }
}
```

## Notes
If a script has taken controls, it and other scripts in the same prim will not be stopped if the Agent enters a "No Outside Scripts" parcel. This is done to keep vehicle control alive and AOs functional. This is an intentional feature. This only applies to the object containing the script - child objects in a linkset (wheels, particle emitters, in vehicles, child objects in huds, etc) will not inherit this immunity. To preserve functionality in child objects, llTakeControls must be issued in each scripted child as well.

## See Also
### Functions
* [[llReleaseControls]]
### Events
* [control](https://wiki.secondlife.com/wiki/control)
