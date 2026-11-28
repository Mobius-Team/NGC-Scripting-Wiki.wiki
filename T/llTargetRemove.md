# [Function](functions): llTargetRemove( [[integer]] handle );
Removes the positional target specified by the integer handle registered with [[llTarget]].

   * [[integer]] **handle** – Integer target handle returned by [[llTarget]] to remove.

## Examples
### Example 1
```LSL
integer target_id;
vector target_pos;

default
{
    state_entry()
    {
        target_pos = llGetPos() + <1.0, 0.0, 0.0>;
        target_id = llTarget(target_pos, 0.5);
    }
    at_target(integer tnum, vector targetpos, vector ourpos)
    {
        if (tnum == target_id)
        {
            llOwnerSay("object is within range of target");
            llOwnerSay("target position: " + (string)targetpos + ", object is now at: " + (string)ourpos);
            llOwnerSay("this is " + (string)llVecDist(targetpos, ourpos) + " meters from the target");
            llTargetRemove(target_id);
        }
    }
    not_at_target()
    {
        llOwnerSay(
            "not there yet - object is at " + (string)llGetPos() + 
            ", which is " + (string)llVecDist(target_pos, llGetPos()) + 
            " meters from the target (" + (string)target_pos + ")"
        );
    }
}
```

## See Also
### Functions
* [[llTarget]]
   * [[llRotTarget]]
   * [[llRotTargetRemove]]
### Events
* [at_target](https://wiki.secondlife.com/wiki/at_target)
   * [not_at_target](https://wiki.secondlife.com/wiki/not_at_target)
