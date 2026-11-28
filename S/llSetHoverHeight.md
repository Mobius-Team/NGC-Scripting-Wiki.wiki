# [Function](functions): llSetHoverHeight( [[float]] height, [[integer]] water, [[float]] tau );
Critically damps the physical object's vertical movement to hover at height (above ground, or above water if water is TRUE) in tau seconds. Do not use with vehicles; call [[llStopHover]] to cancel.

   * [[float]] **height** – Distance to hover above the ground or water.
   * [[integer]] **water** – Boolean. If TRUE, hovers above water too; if FALSE, water is ignored.
   * [[float]] **tau** – Timescale in seconds to critically damp the movement.

Do not use with vehicles.

Use [[llStopHover]] to stop hovering.

## Caveats
* Do not rely on built-in limits. In the past, the difference between the object's initial position and the hover height was limited to 64 meters. Under SL Server 1.26.2 the limit is 4096 meters above the ground level.
* This is not a prim property; stopping or resetting the script stops llSetHoverHeight; same with the similar [[llGroundRepel]]
* If the object tries to go above the height (like, walking up a prim ramp), llSetHoverHeight will pull it back down, unlike the similar [[llGroundRepel]]

## Examples
### Example 1
```LSL
// Put in an attached prim and touch to start floating in air without flying.
// Touch again to drop to the ground.

integer gHovering = FALSE; // are we supposd to be hovering now?

default {
    touch_start(integer total_number) {
        if (!llGetAttached()) {
            llWhisper(0, "Wear me to play.");
            return;
        }

        if (gHovering) {
            llOwnerSay("Releasing you.");
            llStopHover();
        }
        else {
            llOwnerSay("Making you float...");

            // Start hovering 5 meters over our current location.
            vector myPosition = llGetPos();
            llSetHoverHeight(myPosition.z - llGround(ZERO_VECTOR) + 5.0, FALSE, 1.0);
        }

        gHovering = !gHovering; // flip the switch
    }
}
```

## Notes
* It is possible to assign **height** a negative value. If **water** is [TRUE](https://wiki.secondlife.com/wiki/TRUE), this will make the object hover below the water level.
* Unless [[volume detect|llVolumeDetect]] is enabled, negative **height** values when **water** is [FALSE](https://wiki.secondlife.com/wiki/FALSE) will not move the object below the ground level and may cause it to be dragged down the local incline to the nearest low point. Enabling [[volume detect|llVolumeDetect]] will cause negative **height** settings to move the object below the ground level.
* Assigning **height** a value of zero will have the same effect as [[llStopHover]].

## See Also
### Functions
* [[llGroundRepel]] – Same as llSetHoverHeight but does not hover all the time
   * [[llStopHover]] – To stop hovering
