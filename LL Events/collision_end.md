# [Event](events): collision_end( [[integer]] num_detected ){ ; }
Triggered when an avatar or another object stops colliding with the object containing the script. Passes num_detected, representing the number of detected collisions.

* [[integer]] **num_detected** – Total number of detected colliders (usable with llDetected* functions).

## Caveats
* The [[llDetectedKey]], [[llDetectedName]] and the other llDetected* functions can be used in this event to get information about what was detected.
* Phantom objects can never receive trigger collision events.
* `llVolumeDetect(TRUE)` objects get trigger [[collision_start]] and [[collision_end]] but not [[collision]]() events.
* A collision with a hovering avatar does not trigger collisions, unless the avatar turns or moves.
* Only a physical object will get collision events from colliding with a non-physical object.

## Examples
### Example 1
```LSL
collision_end(integer total_number)
{
    llOwnerSay("The collision I've had with " + llDetectedName(0) + "has ended.");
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
* [[collision]]
