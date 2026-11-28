# [Function](functions): llExecCharacterCmd( [[integer]] command, [[list]] options );
Sends a command (specified by command) to the pathing system with options. Currently only supports stopping pathfinding or making the character jump.

   * [[integer]] **command** – Pathfinding command to execute.
   * [[list]] **options** – A list of options for the command (e.g., jump height for CHARACTER_CMD_JUMP).

Currently only supports stopping the current pathfinding operation or causing the character to jump.

## Caveats
* If another script in the same object issues [CHARACTER_CMD_STOP](https://wiki.secondlife.com/wiki/CHARACTER_CMD_STOP) then pathing in all scripts is cancelled.

## Examples
### Example 1
```LSL
vector patrol;
 
default
{
    state_entry()
    {
        patrol = llGetPos();
        llCreateCharacter([CHARACTER_MAX_SPEED, 25, CHARACTER_DESIRED_SPEED, 15.0]);
        state awake;
    }
}
 
state awake
{
    state_entry()
    {
        llSay(0, "I am guarding now");
        list points = [patrol + <5,0,0>, patrol - <5,0,0>];
        llPatrolPoints(points, []);
    }
 
    touch_start(integer total_number)
    {
        state sleep;
    }
}
 
state sleep
{
    state_entry()
    {
        llSay(0, "Going to sleep");
        llExecCharacterCmd(CHARACTER_CMD_SMOOTH_STOP, []);
    }
 
    touch_start(integer total_number)
    {
        patrol = llGetPos();
        //Jump to attention!
        llExecCharacterCmd(CHARACTER_CMD_JUMP, [0.5]);
        state awake;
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
