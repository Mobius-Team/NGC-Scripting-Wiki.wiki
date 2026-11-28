# [Function](functions): llPatrolPoints( [[list]] patrolPoints, [[list]] options );
Directs a pathfinding character to patrol sequentially through the coordinates specified in patrolPoints, configured by options.

   * [[list]] **patrolPoints** – A list of at least two position vectors representing the patrol path.
   * [[list]] **options** – A list of PATROL_* flags and parameters to configure the patrol behavior.

## Caveats
* Must use [[llCreateCharacter]] or script won't compile
* Vertical positions specified for any vectors should be chosen to be as close as possible to the actual height of the terrain requested. Large difference between the provided vertical position and the actual terrain/object will result in failure of the behavior.
* The **patrolPoints** list requires a minimum of two valid vectors.
   * If a vector in the list is outside the nav volume (e.g.: too high,) it will be ignored.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llCreateCharacter([CHARACTER_MAX_SPEED, 25, CHARACTER_DESIRED_SPEED, 15.0]);
        //MAX_SPEED is @ 20 by default
    }

    touch_start(integer total_number)
    {
        list points = [llGetPos() + <5,0,0>, llGetPos() - <5,0,0>];
        llPatrolPoints(points, [PATROL_PAUSE_AT_WAYPOINTS, TRUE]);
    }
}
```

## See Also
### Functions
* [[llCreateCharacter]]
* [[llDeleteCharacter]]
* [[llEvade]]
* [[llExecCharacterCmd]]
* [[llGetClosestNavPoint]]
* [[llFleeFrom]]
* [[llNavigateTo]]
* [[llPatrolPoints]]
* [[llPursue]]
* [[llUpdateCharacter]]
* [[llWanderWithin]]
### Events
* [path_update](https://wiki.secondlife.com/wiki/path_update)
