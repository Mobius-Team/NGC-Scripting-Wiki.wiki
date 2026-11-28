# [Function](functions): [[integer]] llDetectedGroup( [[integer]] number );
Returns TRUE if the detected object or avatar specified by number has the same active group as the prim containing the script. Returns FALSE if the group is not active or if they are not in the group.

   * [[integer]] **number** – Index of the detection information.

Returns [FALSE](https://wiki.secondlife.com/wiki/FALSE) if **number** is out of range.

## Caveats
* There is no way to detect if the prim is in the same group as one of the agent's inactive groups.

## Examples
### Example 1
```LSL
//Gives inventory only to agents with the same active group
default
{
    touch_start(integer total_number)
    {
        if (llDetectedGroup(0) )     //same as llSameGroup(llDetectedKey(0) ) (with llSameGroup, detected must be in the sim)
            llGiveInventory(llDetectedKey(0), llGetInventoryName(INVENTORY_OBJECT, 0) );
        else
            llSay(0, "Wrong active group!");
    }
}
```

## See Also
### Functions
* [[llSameGroup]]
