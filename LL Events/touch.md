# [Event](events): touch( [[integer]] num_detected ){ ; }
Triggered continuously while an avatar touches the object. Passes num_detected, representing the number of touching agents.

* [[integer]] **num_detected** – Total number of touching agents detected (usable with llDetected* functions).

## Caveats
* The [[llDetectedKey]], [[llDetectedName]] and the other llDetected* functions can be used in this event to get information about what was detected.
* If a prim [face](https://wiki.secondlife.com/wiki/face) has [Shared Media](https://wiki.secondlife.com/wiki/Navigating_Shared_Media) enabled and the avatar's viewer supports this feature, LSL scripts will not detect touches on that face. Touches from older clients will be detected.
* Rigged mesh attachments do not support touch events, this is because you can steer your avatar/camera by click dragging your avatar body which is what the rigged mesh replaces. The only way to get a touch event on a rigged mesh attachment is via the right click context menu and clicking the "Touch" button.

## Examples
### Example 1
You can use index 0 through (`num_detected`-1) with the various llDetected... functions to handle simultaneous touches at once.

For example, the following script shows the names of everyone touching it (click and hold) as floating text.

```LSL
list touchers;

default
{
    // Collect names of avatars touching the object.
    touch(integer num_detected)
    {
        integer i;
        for (i = 0; i < num_detected; ++i)
        {
            string name = llDetectedName(i);
            if (llListFindList(touchers, [name]) == -1)
            {
                touchers += name;
            }
        }
        llSetText("I am being touched by " + llList2CSV(touchers) + ".", <1,1,1>, 1);
    }

    // Remove names of avatars as they let go.
    touch_end(integer num_detected)
    {
        integer i;
        for (i = 0; i < num_detected; ++i)
        {
            string name = llDetectedName(i);
            integer index = llListFindList(touchers, [name]);
            touchers = llDeleteSubList(touchers, index, index);
        }
        if (llGetListLength(touchers) > 0)
        {
            llSetText("I am being touched by " + llList2CSV(touchers) + ".", <1,1,1>, 1);
        }
        else
        {
            llSetText("", <1,1,1>, 1);
        }
    }
}
```
### Example 2
For most purposes, it's usually enough to handle just with the first toucher e.g. [[llDetectedKey]](0).

```LSL
default
{
    touch(integer num_detected)
    {
        llOwnerSay("I am being touched by " + llDetectedName(0) + ".");
    }
}
```

## Notes
* On clicking a prim with touch events we trigger touch_start (on first contact), touch (during) and touch_end (as released).

## See Also
### Functions
* [[llSetTouchText]] – Set the pie menu's text for touch-action
* [[llPassTouches]] – Allows clicks captured by a child prim to be passed to the root as well
### Events
* [[touch_start]]
* [[touch_end]]
