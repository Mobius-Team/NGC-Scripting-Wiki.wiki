# [Function](functions): llWanderWithin( [[vector]] origin, [[vector]] dist, [[list]] options );
Directs a pathfinding character to wander around a central coordinate origin, restricted within the bounding distance limits of dist and configured by options.

   * [[vector]] **origin** – Center coordinate position vector to wander about.
   * [[vector]] **dist** – A vector specifying the maximum distance limits (half-extents) along each world-aligned axis from the origin.
   * [[list]] **options** – A list of WANDER_* flags and parameters to configure the wander behavior.

## Caveats
* Must use [[llCreateCharacter]] or script won't compile.
* Wander area is a rough area based on the specified origin, to a specified scale on each axis. So, if `<20, 10, 2>` is specified the object will wander within 20m along the world x-axis, 10m along the world y-axis, and 2m along the world z-axis.
   * if **dist** has any dimension less than 1.0, an error is shouted on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL). **Scale too small. All dimensions must be at least 1.0.**
* When [WANDER_PAUSE_AT_WAYPOINTS](https://wiki.secondlife.com/wiki/WANDER_PAUSE_AT_WAYPOINTS) is enabled, [PU_GOAL_REACHED](https://wiki.secondlife.com/wiki/PU_GOAL_REACHED) and [PU_SLOWDOWN_DISTANCE_REACHED](https://wiki.secondlife.com/wiki/PU_SLOWDOWN_DISTANCE_REACHED) [path_update](https://wiki.secondlife.com/wiki/path_update) events will be trigged when approaching each waypoint.  When this flag is disabled, the aforementioned path_update events will not be triggered when arriving at waypoints.
* Wander area can be limited to a smaller area by introducing obstacles such as walls.
* Vertical positions specified for any vectors should be chosen to be as close as possible to the actual height of the terrain requested. Large difference between the provided vertical position and the actual terrain/object will result in failure of the behavior.
* As for all pathfinding behaviors, DO NOT rely on the detailed implementation here. The wander distance is just a rough estimate. We may change the exact shape on a whim. For fun. Or because it seems better that way. Or to ensure that you aren't relying on the detailed implementation. Don't make this another PATHBUG-69. :)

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
        llWanderWithin(llGetPos(), <10.0, 10.0, 5.0>, [WANDER_PAUSE_AT_WAYPOINTS, TRUE]);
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
