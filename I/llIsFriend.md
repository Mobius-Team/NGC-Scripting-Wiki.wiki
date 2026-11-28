# [Function](functions): [[integer]] llIsFriend( [[key]] agent_id );
Returns TRUE if agent_id and the owner of the script are friends, and FALSE otherwise.

   * [[key]] **agent_id** – UUID of the agent to check.

* If the prim is owned by a group this function behaves identically to [[llSameGroup]]
* This function will return [FALSE](https://wiki.secondlife.com/wiki/FALSE) under the following edge cases:
   * If neither the owner, nor the target agent are in the region.
   * If the agent_id does not specify an agent.

## Caveats
* You are not your own friend.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSensorRepeat("", NULL_KEY, AGENT, 95, PI, 10);
    }

    sensor(integer count)
    {
        integer index;
        for (index = 0; index < count; ++index)
        {
            string is_is_not = " is NOT ";
            if (llIsFriend(llDetectedKey(index)))
            {
                is_is_not = " is ";
            }
            llSay(0, llDetectedName(index) + is_is_not + "a friend.");
        }
    }
}
```

## See Also
### Functions
* [[llDetectedGroup]]
   * [[llSameGroup]]
