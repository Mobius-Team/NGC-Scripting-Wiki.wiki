# [Event](events): collision( [[integer]] num_detected ){ ; }
Triggered continuously while an avatar or another object is colliding with the object containing the script. Passes num_detected, representing the number of detected collisions.

* [[integer]] **num_detected** – Total number of detected colliders (usable with llDetected* functions).

## Caveats
* The [[llDetectedKey]], [[llDetectedName]] and the other llDetected* functions can be used in this event to get information about what was detected.
* Max number detected is 8.
* Smallest repeat rate is approximatively 0.13 seconds.
* Will not detect collisions with [ground](https://wiki.secondlife.com/wiki/ground); use [[land_collision]] instead.
* Will not detect collisions between an avatar sitting on the task and the task itself (avatars are linked to objects they sit on so there is no collision, use the [[changed]] event to detect sits).
* Phantom objects can never receive trigger collision events.
* `llVolumeDetect(TRUE)` objects get trigger [[collision_start]] and [[collision_end]] but not [[collision]]() events.
* A collision with a hovering avatar does not trigger collisions, unless the avatar turns or moves.
* A collision with a physical object or avatar resting on object does not continuously trigger collisions but for a few times, unless there is movement.
* Only a physical object will get collision events from colliding with a non-physical object.

## Examples
### Example 1
```LSL
//Will turn phantom when someone bumps into it if on the list

list access_list = ["Governor Linden"];

default
{
    collision(integer num_detected)
    {
        if(~llListFindList(access_list, (list)llDetectedName(0)))
        {
            llSetStatus(STATUS_PHANTOM, TRUE);
        }
    }
}
```

## See Also
### Functions
* [[llPassCollisions]]
* [[llCollisionFilter]]
* [[llCollisionSound]]
* [[llCollisionSprite]]
* [[llVolumeDetect]]
### Events
* [[collision_start]]
* [[collision_end]]
