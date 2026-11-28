# [Function](functions): llCollisionSound( [[string]] impact_sound, [[float]] impact_volume );
Suppresses default collision sounds and replaces default impact sounds with impact_sound at the volume level specified by impact_volume. Supply an empty string to only suppress collision sounds.

   * [[string]] **impact_sound** – UUID of a sound, the name of a sound in the prim's inventory, or an empty string to suppress sounds.
   * [[float]] **impact_volume** – Volume level to set, between 0.0 (silent) and 1.0 (loud).

If **impact_sound** is an empty string then the collision sound is suppressed.

If **impact_volume** is set to zero the collision particles are suppressed.

## Caveats
* If this function is used to suppress collision sounds, NO sound will be generated even if the suppressed object collides with an unsuppressed object (there will be no sound from the unsuppressed object either).

## Examples
### Example 1
```LSL
//Play Sound When Collision Occurs With Other Object Or An AGENT
//Creator: TonyH Wrangler

string sound = "ed124764-705d-d497-167a-182cd9fa2e6c"; //uuid or name of item in inventory

default
{
    state_entry()
    {
        llCollisionSound(sound, 1.0);
    }
}
```

## See Also
### Functions
* [[llCollisionFilter]]
   * [[llCollisionSprite]]
### Events
* [collision_start](https://wiki.secondlife.com/wiki/collision_start)
   * [collision](https://wiki.secondlife.com/wiki/collision)
   * [collision_end](https://wiki.secondlife.com/wiki/collision_end)
