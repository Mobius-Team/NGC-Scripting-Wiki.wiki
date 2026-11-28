# [Function](functions): [[integer]] llSameGroup( [[key]] uuid );
Returns TRUE if the agent or object specified by uuid is in the same region (simulator) and shares the same active group as the prim containing the script; returns FALSE otherwise.

   * [[key]] **uuid** – UUID of the group, avatar, or prim to check.

The group of the prim the script is in is...
* The group the prim is set-to
* The group the prim is deeded-to 
* The group the prim is otherwise [owned by](https://wiki.secondlife.com/wiki/Owner)
* If no group information is set, the Mono used for this is [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY).

The group of the **uuid** is...
* If **uuid** is a prim (known to the [region](https://wiki.secondlife.com/wiki/region))...
   * and it is an [attachment](https://wiki.secondlife.com/wiki/attachment), the active group of the owner*
   * The group the prim is set-to
   * The group the prim is deeded-to 
   * The group the prim is otherwise owned by
   * If no group information is set, the Mono used for this is [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY).
* If **uuid** is an [avatar](https://wiki.secondlife.com/wiki/avatar) (known to the [region](https://wiki.secondlife.com/wiki/region))...
   * The active group of the avatar.
   * If no group information is set, the Mono used for this is [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY).
* Otherwise, treat **uuid** AS the Mono.
   * This means that instead of doing "Is the script's prim in the same group as **uuid**?", it becomes "Is the Mono of the script's prim equal to **uuid**?"

**Note:** No group, prim, or avatar share the same **uuid**.

In pseudocode:

```LSL
integer llSameGroup(key uuid){
    key group = getGroupKey(llGetKey());
    if(uuid == group)
        return TRUE;
    if(getGroupKey(uuid) == group)
        return TRUE;
    return FALSE;
}
```

This function compares the Mono of the [prim](https://wiki.secondlife.com/wiki/prim) containing the script to that of the Mono of what **uuid** describes.
It answers these two questions:
* "Is the script's prim in the same [group](https://wiki.secondlife.com/wiki/group) as **uuid**?"
* "Is the Mono of the script's prim equal to **uuid**?"

## Caveats
* Not so obvious is that it returns [TRUE](https://wiki.secondlife.com/wiki/TRUE) if the [object](https://wiki.secondlife.com/wiki/object) is not set to a group (i.e. "(none)") and either the [AV](https://wiki.secondlife.com/wiki/avatar) with the given [[key]] has no group active or the function is called with a [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY).

## Examples
### Example 1
```LSL
// Gives inventory object only to agents with the same active group

default
{
    touch_start(integer total_number)
    {
        key id = llDetectedKey(0);

        integer sameGroup = llSameGroup(id);
//      same as llDetectedGroup(i) (with llDetectedGroup, detected does not need to be in the sim)

        if (sameGroup)
        {
            integer numberOfObjectsInPrim = llGetInventoryNumber(INVENTORY_OBJECT);

            if (numberOfObjectsInPrim)
                llGiveInventory(id, llGetInventoryName(INVENTORY_OBJECT, 0));
        }
        else
        {
            llRegionSayTo(id, 0, "Wrong active group!");
        }
    }
}
```

## Notes
To determine if an avatar is an object's owner when deeded to group, you should use a function similar to that provided for [[llGetOwner]]().

The following uses llSameGroup() to determine if a [parcel](https://wiki.secondlife.com/wiki/parcel) is [rezzable](https://wiki.secondlife.com/wiki/Rez) based on the object's active group and parcel details. Useful for preventing unnecessary rez failure notices from various types of attached objects (e.g. guns, water/skywalk [HUD](https://wiki.secondlife.com/wiki/HUD)s, etc).

```LSL
/*
  By Aryn Gellner
  pos - position (in region coordinates) to check against.
  * Additional Land Owner Test added by Ruthven Willenov, simplified by Strife
*/
 
integer is_rezzable(vector pos)
{
    integer parcel_flags = llGetParcelFlags(pos);
    if (parcel_flags & PARCEL_FLAG_ALLOW_CREATE_OBJECTS)
    {
        return true; //Anyone can rez. No further checks are needed.
    }

    //Ok, not just anyone can rez. Maybe they share an owner or the land allows for group rezzing.
    //So let's get the parcel owner_id and group_id

    list details = llGetParcelDetails(pos, [PARCEL_DETAILS_OWNER, PARCEL_DETAILS_GROUP]);

    if (llList2Key(details, 0) == llGetOwner())
    {
        return TRUE; //Owner can always rez.
    }

    //Since what we are going to return is a boolean just return the result of the boolean expression.
    return (parcel_flags & PARCEL_FLAG_ALLOW_CREATE_GROUP_OBJECTS) && llSameGroup(llList2Key(details, 1));
}
```

## See Also
### Functions
* [[llDetectedGroup]] – Used in conjunction with detection events
   * [[llGetAttachedList]] – Together with [[llGetObjectDetails]] and [OBJECT_GROUP](https://wiki.secondlife.com/wiki/OBJECT_GROUP), it can be used to determine the active group of an avatar that is wearing at least one non-HUD attachment.
