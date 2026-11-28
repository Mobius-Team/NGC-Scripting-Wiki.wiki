# [Function](functions): llCreateCharacter( [[list]] options );
Converts the linkset containing the script into a pathfinding character entity (required to use pathfinding functions) using the specified options.

   * [[list]] **options** – A list of key-value pairs specifying the character's configuration options.

By default, the character's shape will be an upright capsule approximately the size of the linkset, adjustable via the options list.  The linkset must use the land impact accounting system introduced with the mesh project.
If called on an existing character, all unspecified parameters other than character size will revert to their defaults (if not specified, character size will not change). This is STRONGLY preferred over calling [[llDeleteCharacter]]() followed by [[llCreateCharacter]]() as it is much, much less taxing on the server.

## Caveats
(subject to change)
* You only need to use one llCreateCharacter call per object, calling multiple times has no effect.
* One script can contain an llCreateCharacter call and other scripts can exploit that with other path functions that require it.
* llCreateCharacter status survives state changes, script resets, and rezzing.
* llCreateCharacter is always required for all pathing functions.
* When an object becomes a character, its [physics weight](https://wiki.secondlife.com/wiki/Mesh/Mesh_physics#Physics_Resource_Cost) becomes fixed at 15.
* If we have multiple scripts containing llCreateCharacter in the same object nothing untoward happens.
* If multiple scripts use conflicting path functions in the same object (different prims or the same prim) one will take precedence randomly (apparently).
* [CHARACTER_MAX_SPEED](https://wiki.secondlife.com/wiki/CHARACTER_MAX_SPEED) - See PATHBUG-42 - In testing, we have found a desired speed of 10m/s to be plenty fast most uses and that higher speeds may produce unexpected results (particularly when navigating tight spaces or making sharp turns). March 15, 2012
* [CHARACTER_MAX_ANGULAR_ACCEL](https://wiki.secondlife.com/wiki/CHARACTER_MAX_ANGULAR_ACCEL) min = 1.5708
* The character's shape is a capsule (cylinder with spherical ends) with a length (from tip to tip) and a circular cross section of some radius. These two size parameters are what is controlled by the [CHARACTER_LENGTH](https://wiki.secondlife.com/wiki/CHARACTER_LENGTH) and [CHARACTER_RADIUS](https://wiki.secondlife.com/wiki/CHARACTER_RADIUS) params respectively.
* Note that the character's true "length" cannot be smaller than twice the radius plus 0.1m; however, you're welcome to specify a value lower than that (but more than zero) -- the script shouldn't complain. 
* The capsule is usually oriented vertically. Use [[CHARACTER_ORIENTATION](https://wiki.secondlife.com/wiki/[CHARACTER_ORIENTATION), [HORIZONTAL](https://wiki.secondlife.com/wiki/HORIZONTAL)] if you need your character to be horizontal.
   * Use a vertical capsule whenever possible; horizontal capsules may become stuck more easily than vertical capsules.
* Removing the script from a prim will not stop pathing behavior, in the same way that particles and hover text remain. However, if the character encounters an error state, it will be unable to recover since there is no original script to get error handling from. Removing scripts from actively used characters is NOT recommended.  To stop a pathing command use `[[llExecCharacterCmd]]([CHARACTER_CMD_STOP](https://wiki.secondlife.com/wiki/CHARACTER_CMD_STOP), [])`. 
* The root prim's position determines the characters height above the surface; if your character sinks under the surface or is too high above it adjust the relative position of the root prim to the rest of the linkset (or create a new root prim, which you might texture invisible, to control your character's apparent height).
* The default value of [CHARACTER_STAY_WITHIN_PARCEL](https://wiki.secondlife.com/wiki/CHARACTER_STAY_WITHIN_PARCEL) depends on the [CHARACTER_TYPE](https://wiki.secondlife.com/wiki/CHARACTER_TYPE).
   * If [CHARACTER_TYPE](https://wiki.secondlife.com/wiki/CHARACTER_TYPE) is set to anything other than [CHARACTER_TYPE_NONE](https://wiki.secondlife.com/wiki/CHARACTER_TYPE_NONE), then [CHARACTER_STAY_WITHIN_PARCEL](https://wiki.secondlife.com/wiki/CHARACTER_STAY_WITHIN_PARCEL) will default to [TRUE](https://wiki.secondlife.com/wiki/TRUE), so always explicitly set [CHARACTER_STAY_WITHIN_PARCEL](https://wiki.secondlife.com/wiki/CHARACTER_STAY_WITHIN_PARCEL) to [FALSE](https://wiki.secondlife.com/wiki/FALSE) if you don't want the character to stop at parcel borders.

## Examples
### Example 1
```LSL
create_character()
{
//  Clear any previous character behaviors
    llDeleteCharacter();

//  MAX_SPEED is @ 20 by default
    llCreateCharacter([ CHARACTER_MAX_SPEED, 25,
                        CHARACTER_DESIRED_SPEED, 15.0]);
}

patrol_around(vector targetPos)
{
    list points = [targetPos + <5, 0, 0>, targetPos - <5, 0, 0>];
    llPatrolPoints(points, []);
}

default
{
    on_rez(integer start_param)
    {
        llResetScript();
    }

    state_entry()
    {
        create_character();
    }
 
    touch_start(integer num_detected)
    {
        patrol_around(llGetPos());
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
* [[llGetStaticPath]]
* [[llFleeFrom]]
* [[llNavigateTo]]
* [[llPatrolPoints]]
* [[llPursue]]
* [[llUpdateCharacter]]
* [[llWanderWithin]]
### Events
* [path_update](https://wiki.secondlife.com/wiki/path_update)
