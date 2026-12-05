# [Event](events): touch_end( [[integer]] num_detected ){ ; }
Triggered when an avatar stops touching the object. Passes num_detected, representing the number of touching agents.

* [[integer]] **num_detected** – Total number of touching agents detected (usable with llDetected* functions).

## Caveats
* The [[llDetectedKey]], [[llDetectedName]] and the other llDetected* functions can be used in this event to get information about what was detected.
* If a prim [face](https://wiki.secondlife.com/wiki/face) has [Shared Media](https://wiki.secondlife.com/wiki/Navigating_Shared_Media) enabled and the avatar's viewer supports this feature, LSL scripts will not detect touches on that face. Touches from older clients will be detected.
* Rigged mesh attachments do not support touch events, this is because you can steer your avatar/camera by click dragging your avatar body which is what the rigged mesh replaces. The only way to get a touch event on a rigged mesh attachment is via the right click context menu and clicking the "Touch" button.

## Examples
### Example 1
You can use index 0 through (`num_detected`-1) with the various llDetected... functions to handle simultaneous touches at once.

For most purposes, it's usually enough to handle just with the first toucher e.g. [[llDetectedKey]](0). It is rare (but not impossible) for `num_detected` to be greater than 1.

```LSL
default
{
    touch_start(integer num_detected)
    {
        llResetTime();
    }

    touch_end(integer num_detected)
    {
        llInstantMessage(llDetectedKey(0), "You held the mouse button down for " + (string) llGetTime() + " seconds");
    }
}
```
### Example 2
This next example demonstrates detecting when the owner of the object clicks-and-holds on the object for 1 second in order perhaps to access a management menu or similar, Normal brief clicks are distinguished.

```LSL
default
{
    touch_start(integer num_detected)
    {
        llResetTime(); // Set llGetTime to 0
    }

    touch_end(integer num_detected)
    {
        // Check how much time elapsed since touch_start
        if (llGetTime() <= 1.0)
        {
            // The user did a normal quick click on the object
            // Execute actions for normal clicks...
        }
        else
        {
            // The owner has touched this object for longer than 1 second
            // Execute some special feature such as issuing a management dialog...
        }
    }
}
```

## Notes
* If using a touch to change states be careful about the touch_ event order. **The best advice is NOT to do state changes from within touch_start.** Use touch_end and do the state change there. Changing state from within touch_start can cause the next occurrence of THAT touch_start code to be missed.  

* On clicking a prim with touch events we trigger touch_start (on first contact), touch (during) and touch_end (as released).

## See Also
### Functions
* [[llPassTouches]]
### Events
* [[touch_start]]
* [[touch]]
