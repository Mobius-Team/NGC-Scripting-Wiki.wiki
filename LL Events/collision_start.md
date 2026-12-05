# [Event](events): collision_start( [[integer]] num_detected ){ ; }
Triggered when an avatar or another object first begins colliding with the object containing the script. Passes num_detected, representing the number of detected collisions.

* [[integer]] **num_detected** – Total number of detected colliders (usable with llDetected* functions).

## Caveats
* The [[llDetectedKey]], [[llDetectedName]] and the other llDetected* functions can be used in this event to get information about what was detected.
* Will not detect collisions with ground.  Use [[land_collision_start]] instead.
* Phantom objects can never receive trigger collision events.
* `llVolumeDetect(TRUE)` objects get trigger [[collision_start]] and [[collision_end]] but not [[collision]]() events.
* A collision with a hovering avatar does not trigger collisions, unless the avatar turns or moves.
* Only a physical object will get collision events from colliding with a non-physical object.

## Examples
### Example 1
```LSL
default
{
    collision_start(integer num)
    {
        llSay(0,"No pushing.");
    }
}
```
### Example 2
```LSL
 // This example loops through all detected collisions
default
{
    collision_start(integer num)
    {
        integer index;
        for(index = 0; index < num; index++) {
            llSay(0,llDetectedName(index) + " bumped into me!");
        }
    }
}
```
### Example 3
```LSL
list DetectedAvatars = [];
default
{
    state_entry()
    {
        llVolumeDetect(TRUE); // Enable detection of people colliding with object....
    }
    collision_start(integer detected)
    {
        integer index = llListFindList(DetectedAvatars, [llDetectedKey(0)]);
        if (index == -1)
        {
            llInstantMessage(llDetectedKey(0), " Welcome to the Community");
            DetectedAvatars = llListInsertList(DetectedAvatars, [llDetectedKey(0)], -1);

            if (llGetListLength(DetectedAvatars) == 2)
            {
                DetectedAvatars = llDeleteSubList(DetectedAvatars, 1, 2);
            }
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
* [[collision]]
* [[collision_end]]
