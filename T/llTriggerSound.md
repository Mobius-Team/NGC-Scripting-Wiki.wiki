# [Function](functions): llTriggerSound( [[string]] sound, [[float]] volume );
Plays specified sound once at volume, centered at the object's current position but not attached (does not move with the object and cannot be stopped or adjusted). Does not affect attached sounds.

   * [[string]] **sound** – Name of a sound in the prim's inventory, or a UUID.
   * [[float]] **volume** – Volume level to set, between 0.0 (silent) and 1.0 (loud).

If the object moves the sound does not move with it.

Use [[llPlaySound]] to play a sound attached to the object.

## Caveats
* Sounds played from a HUD using llTriggerSound are audible inworld. To make sounds from a HUD audible only to the wearer, use [[llPlaySound]].
* Playing sounds is throttled. If the average number of played sounds per second exceeds the limit (22 sounds/s), all sounds from the object are suppressed until the average falls sufficiently. The throttle is per object, not per link or per script, so multiple links cannot be used to overcome the throttle.
   * Once the throttle is hit, the following error will be shown in debug channel: "Too many sound requests.  Throttled until average falls."

## Examples
### Example 1
```LSL
//When touched, object containing this script will trigger the sound entered.
//This function allows object to trigger sound even if attached to an avatar (AGENT)
//Creator: TonyH Wrangler

string sound = "ed124764-705d-d497-167a-182cd9fa2e6c"; //uuid or name of item in inventory

default
{
    touch_start(integer total_num)
    {
        llTriggerSound(sound, 1.0);
    }
}
```

## See Also
### Functions
* [[llPlaySound]]
   * [[llTriggerSoundLimited]]
   * [[llLinkPlaySound]] – Can be used to trigger sounds in other prims in the linkset.
