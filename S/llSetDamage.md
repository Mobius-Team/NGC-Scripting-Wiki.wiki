# [Function](functions): llSetDamage( [[float]] damage );
Sets the amount of damage delivered when this object hits an avatar. The object is immediately destroyed upon inflicting damage, and no collision event is triggered.

   * [[float]] **damage** – Float damage value to set (range -100.0 for full heal to 100.0 for instant kill).

For an avatar to take damage when the object collides with an avatar...
* The object must not be [phantom](https://wiki.secondlife.com/wiki/STATUS_PHANTOM) or [[llVolumeDetect]]([TRUE](https://wiki.secondlife.com/wiki/TRUE))
* The avatar must be on the land where "Safe (no damage)" is disabled.
   * The object however does not need to be on or even partially over damage enabled land.

When these preconditions are met, the avatar receives the damage, and the object will [[die|llDie]] without calling the collision events.

## Caveats
* **damage** is a [Prim Property](https://wiki.secondlife.com/wiki/Prim_Properties), and may be applied even if there is no running script.
* If **damage** is 100.0 or greater, the object will instantly [kill](https://wiki.secondlife.com/wiki/death) even a fully healthy avatar.
* If **damage** is less than zero, the avatar will he healed for the indicated amount.
* If a damage enabled object hits a physics enabled object that one or more avatars are sitting on, damage will be distributed to all seated avatars.

## Examples
### Example 1
```LSL
//Simple autokiller bullet:
// This will instantly "kill" on collision if contact is made with avatar on damage enabled land.

default
{
    on_rez(integer param) // Becomes active when rezzed.
    {
        llSetDamage(100.0); // Set the damage to maximum.
        llSensor("", "", AGENT, 96.0, PI); // Sweep a 96 meter sphere searching for agents.
    }
    sensor(integer num) // If an agent is detected...
    {
        llSetStatus(STATUS_PHYSICS, TRUE); // Enable physics to allow physical movement.
        llSetTimerEvent(10.0); // Set a 10 second timer.
        llMoveToTarget(llDetectedPos(0), 0.5); // Move to the detected position.
    }
    no_sensor() // If no agents are detected...
    {
        llDie(); // Auto destruct.
    }
    timer() // If we missed our target...
    {
        llDie(); // Auto destruct.
    }
}
```

## See Also
### Articles
* [Damage](https://wiki.secondlife.com/wiki/Damage) – How damage works in Second Life
   * [Death](https://wiki.secondlife.com/wiki/Death) – The concept of death in Second Life
   * [Combat](https://wiki.secondlife.com/wiki/Combat) – Combat in Second Life
   * [Weapon](https://wiki.secondlife.com/wiki/Weapon) – Weapons in Second Life
