# [Function](functions): [[list]] llGetAgentList( [[integer]] scope, [[list]] options );
Requests a list of avatar UUID keys for agents currently in the region, limited by scope. Returns a list of keys or a list containing an error message string.

   * [[integer]] **scope** – Scope flag (AGENT_LIST_PARCEL, AGENT_LIST_PARCEL_OWNER, or AGENT_LIST_REGION) to filter the returned agents.
   * [[list]] **options** – A list of options to apply (currently unused).

## Caveats
* There is no guaranteed understandable order or randomness to the list returned.
* Will only return up to 100 agents.
* Ghosts, agents that leave behind a corrupted presence and agents in [God Mode](https://wiki.secondlife.com/wiki/God_Mode) depending on the level will have NULL_KEY returned instead of their real key with [[llGetAgentList]](). There is also an issue with a certain type of ghosted agent still returning a key too. Perhaps check each key against [[llGetAgentSize]]() to verify if they're really in the sim or not; none of the above anomalies affect [[llGetAgentSize]]().

## Examples
### Example 1
To check if an avatar is in the same sim, please check whether [[llGetAgentSize]] does NOT return [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR). It's much faster and easier than calling [[llGetAgentList]] and running through the list to compare a given key with each list item.
As of now, this function does not have a delimiter for its option list. This means, the function MIGHT return up to a hundred avatar keys. You'll need a lot of free memory to be able to store those keys, be warned of possible [STACK_HEAP_COLLISION_ERROR](https://wiki.secondlife.com/wiki/STACK_HEAP_COLLISION_ERROR)s.

```LSL
//Displays up to 100 avatar key: name pairs detected in the entire region

default
{
    touch_start(integer total_number)
    {
        list avatarsInRegion = llGetAgentList(AGENT_LIST_REGION, []);
        integer numOfAvatars = llGetListLength(avatarsInRegion);

        // if no avatars, abort avatar listing process and give a short notice
        if (!numOfAvatars)
        {
            llOwnerSay("No avatars found within the region!");
            return;
        }

        integer index;
        while (index < numOfAvatars)
        {
            key id = llList2Key(avatarsInRegion, index);
            string name = llKey2Name(id);

            llOwnerSay(name + " [ " + (string)id + " ]");
            ++index;
        }
    }
}
```
### Example 2
```LSL
//  Orders new list based on distance
//  and returns names and distances on touch

default
{
    touch_start(integer num_detected)
    {
        list keys = llGetAgentList(AGENT_LIST_REGION, []);
        integer numberOfKeys = llGetListLength(keys);

        vector currentPos = llGetPos();
        list newkeys;
        key thisAvKey;

        integer i;
        for (i = 0; i < numberOfKeys; ++i) {
            thisAvKey = llList2Key(keys,i);
            newkeys += [llRound(llVecDist(currentPos,
                            llList2Vector(llGetObjectDetails(thisAvKey, [OBJECT_POS]), 0))),
                        thisAvKey];
        }
  
        newkeys = llListSort(newkeys, 2, FALSE);     //  sort strided list by descending distance

        for (i = 0; i < (numberOfKeys * 2); i += 2) {
            llOwnerSay(llGetDisplayName(llList2Key(newkeys, i+1))
                +" ["+ (string) llList2Integer(newkeys, i) + "m]");
        }
    }
}
```

## See Also
### Functions
* [[llGetRegionAgentCount]]
