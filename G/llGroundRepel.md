# [Function](functions): llGroundRepel( [[float]] height, [[integer]] water, [[float]] tau );
Critically damps the object's vertical motion to height (using critical damping timescale tau) if it is within height * 0.5 of the terrain (or water level if water is TRUE). Only works on physics-enabled objects; do not use with vehicles.

   * [[float]] **height** – Target distance in meters above the ground or water.
   * [[integer]] **water** – Boolean. If TRUE, damp relative to the higher of land and water; if FALSE, damp relative to land only.
   * [[float]] **tau** – Timescale in seconds to critically damp the movement.

Does not pull the object down if it is stuck higher than that, unlike the similar [[llSetHoverHeight]].

To stop llGroundRepel, this seems to work: `llGroundRepel(0.0, FALSE, 0.0)`

Do not use with vehicles.

## Caveats
* This is not a prim property; stopping or resetting the script stops llGroundRepel; same with the similar [[llSetHoverHeight]]
* Crossing a sim border will cancel llGroundRepel, unlike [[llSetHoverHeight]]
* A negative height value allows you to hover underwater, same as [[llSetHoverHeight]]
* A previous version of this page suggested that [[llStopHover]] will stop llGroundRepel, but it does not

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSetStatus(STATUS_PHYSICS, TRUE);
        llGroundRepel(0.5, TRUE, 0.2); // In a 1/2 meter cube this is roughly the minimum height for any noticeable effect.
        // to
        llGroundRepel(4096.0, TRUE, 0.2); // There is no restrictive maximum.
        // However as the prim reaches 4096 meters (bear in mind the prim height will be (float height + ground height))
        // it will be too high to be allowed to exist.
    }
}// This is actually a remarkably fast way to go straight up!!
```

## See Also
### Functions
* [[llSetHoverHeight]] – Similar to llGroundRepel, but also pulls down
