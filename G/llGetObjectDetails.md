# [Function](functions): [[list]] llGetObjectDetails( [[key]] id, [[list]] params );
Returns a list containing the requested parameters of the specified avatar or object id, retrieved in the order requested by params.

   * [[key]] **id** – UUID of the avatar or prim (in the same or adjacent regions) to query.
   * [[list]] **params** – A list of OBJECT_* flags specifying the attributes to retrieve.

**id Parameter**

**id** holds the [UUID](https://wiki.secondlife.com/wiki/UUID) of the avatar or prim this function is going to get the details of.

If **id** is not found in the region, adjacent regions are searched for avatars which match **id**. An avatar is only considered to have been found if it is inside the region, or within a 34 meter zone outside the region boundaries (see diagram). A single valid result may be returned after the avatar leaves this zone.

**params Parameter**

The **params** list is used to indicate the object attributes of interest. The order they are supplied in determines the order of the corresponding return values in the return list.

* *If **params** contains unsupported integer values, `OBJECT_UNKNOWN_DETAIL` is placed in the output list.
   * If **params** contains non-[[integer]] types, those values will be silently ignored.

An empty list if **id** is not found.
`OBJECT_UNKNOWN_DETAIL` is returned when passed an invalid integer parameter.

## Caveats
* [OBJECT_ROT](https://wiki.secondlife.com/wiki/OBJECT_ROT) will return an accurate facing for Avatars seated or in mouselook, but only a rough direction otherwise.
* Adjacent regions are not searched for prims which match **id**.
* Information for avatars that can no longer be found will still be available for a short period (about 45 seconds) but it is not updated.
* Items in **params** that are not integers are silently ignored, `OBJECT_UNKNOWN_DETAIL` is not returned.
* This function does not return information about items in inventory.
* [[llTargetOmega]] will only effect the return of [OBJECT_ROT](https://wiki.secondlife.com/wiki/OBJECT_ROT) if the object is [physical](https://wiki.secondlife.com/wiki/STATUS_PHYSICS). If the object is not physical then the original start rotation is returned, [[llTargetOmega]] is a client side effect.
* `OBJECT_SCRIPT_MEMORY` reports the maximum memory that all scripts in an object could use, not the actual amount of real memory currently used.  In particular, [Mono](https://wiki.secondlife.com/wiki/Mono) scripts only report the default 64K or what they chose with [[llSetMemoryLimit]], not the current dynamic allocation that is only accessible from within the script. For [LSO](https://wiki.secondlife.com/wiki/LSO) scripts, the 16K is real usage in all cases. In practice, this makes the number reported a worst case scenario.
* `OBJECT_RUNNING_SCRIPT_COUNT` includes crashed scripts in its count.
* `OBJECT_REZZER_KEY` will return [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY) for objects rezzed prior to server version 16.01.16.310114
* Objects copied in-world between server versions 16.01.16.310114 & 16.10.14.320687 return the object's creator key for rezzer key.
* Child prims linked before server version 17.11.11.510664 return the root prim's rezzer key.
* Child prims delinked before server version 17.11.11.510664 return NULL_KEY for rezzer key.
* When targeting an agent with `OBJECT_REZZER_KEY` while they are sitting on an object, the rezzer key of the object's root prim is returned.
* When targeting an attachment with `OBJECT_MASS`, the mass of the avatar (or that of the avatar's sat-upon object) is returned.
* Since `OBJECT_GROUP` returns [NULL_KEY](https://wiki.secondlife.com/wiki/NULL_KEY) for avatars, a workaround is required to acquire an avatar's active group. A common approach is to query the avatar's attachments with [[llGetAttachedList]] and if at least one is found, get the OBJECT_GROUP for that attachment as it is likely to match the avatar's group.

## Examples
### Example 1
```LSL
// Show some basic details for the colliding object/avatar. Note that group will be NULL_KEY for avatars.
default
{
    collision_start(integer num_detected)
    {
      key  id      = llDetectedKey(0);
      list details = llGetObjectDetails(id, ([OBJECT_NAME, OBJECT_DESC,
                            OBJECT_POS, OBJECT_ROT, OBJECT_VELOCITY,
                            OBJECT_OWNER, OBJECT_GROUP, OBJECT_CREATOR]));
      llShout(PUBLIC_CHANNEL, "UUID: " + (string)id
                    + "\nName: "          + llList2String(details, 0)
                    + "\nDescription: "  + llList2String(details, 1)
                    + "\nPosition: "      + llList2String(details, 2)
                    + "\nRotation: "       + llList2String(details, 3)
                    + "\nVelocity: "       + llList2String(details, 4)
                    + "\nOwner: "          + llList2String(details, 5)
                    + "\nGroup: "          + llList2String(details, 6)
                    + "\nCreator: "        + llList2String(details, 7));
    }
}
```
### Example 2
```LSL
// group join inviter
// gets the name of the object's active group from the online group profile

key groupNameRequestId;
key groupKey;
string groupName;

init()
{
    // WARNING:
    // different prims can have different active groups!!!

    // get the key of the root prim's group
    groupKey = llList2Key(llGetObjectDetails(llGetLinkKey(LINK_ROOT), [OBJECT_GROUP]), 0);

    // request the name of the root prim's group
    groupNameRequestId = llHTTPRequest("http://world.secondlife.com/group/" + (string)groupKey, [], "");
}

default
{
    state_entry()
    {
        init();
    }

    touch_start(integer num_detected)
    {
        if (groupKey == NULL_KEY || groupName == "")
            return;

        key id = llDetectedKey(0);
        llInstantMessage(id,
            "Click the link to join the group '" + groupName + "'\n"
            + "secondlife:///app/group/" + (string)groupKey + "/about");
    }

    http_response(key request_id, integer status, list metadata, string body)
    {
        if (request_id != groupNameRequestId)
            return;

        list args = llParseString2List(body, ["title"], []);
        groupName = llList2String(llParseString2List(llList2String(args, 1), [">", "<", "/"], []), 0);
    }
}
```
### Example 3
```LSL
// aim & shoot
default
{   state_entry()
    {   llRequestPermissions(llGetOwner(), PERMISSION_TAKE_CONTROLS);
    }
    control(key id, integer pressed, integer change) 
    {   if(change & pressed & CONTROL_ML_LBUTTON)
            llSensor("", "", AGENT|PASSIVE|ACTIVE, 96.0, PI/16.0);
    }
    run_time_permissions(integer perm)
    {   if(perm&PERMISSION_TAKE_CONTROLS)
            llTakeControls(CONTROL_ML_LBUTTON, TRUE, TRUE); 
    }
    sensor(integer n)
    {   key uuid=llDetectedKey(0);
        list a = llGetObjectDetails(uuid, ([
            OBJECT_NAME, OBJECT_DESC, OBJECT_POS, OBJECT_ROT,
            OBJECT_VELOCITY,OBJECT_OWNER, OBJECT_GROUP, OBJECT_CREATOR]));
        llOwnerSay("UUID: " + (string)uuid +
            "\nName: \"" + llList2String(a,0)+ "\"" +
            "\nDecription: \"" + llList2String(a,1) + "\"" +
            "\nPosition: " + llList2String(a,2) +
            "\nRotation: " + llList2String(a,3) +
            "\nVelocity: " + llList2String(a,4) +
            "\nOwner: " + llList2String(a,5) +
            "\nGroup: " + llList2String(a,6) +
            "\nCreator: " + llList2String(a,7)
        );
    }
}
```
### Example 4
```LSL
// Object Script Time
default
{
    touch_start(integer num_detected)
    {
        llOwnerSay(llGetObjectName()+" Script Time: "+llList2String(llGetObjectDetails(llGetKey(), [OBJECT_SCRIPT_TIME]), 0));
    }
}
```

## Notes
See Link/Get for some link related helper functions. Also see [[llGetLinkPrimitiveParams]] if you need to get the position and rotation of a linked prim.

```LSL
integer isLindenTreeOrGrass(key id){
    //Check if it's an OPT_OTHER and not an attachment, which makes it a Linden tree or grass!
    list out = llGetObjectDetails(id, [OBJECT_PATHFINDING_TYPE, OBJECT_ATTACHED_POINT]);
    return (llList2Integer(out, 0) == OPT_OTHER) && !llList2Integer(out, 1);
}
```

## See Also
### Functions
* [[llKey2Name]]
   * [[llGetPrimitiveParams]]
   * [[llSetLinkPrimitiveParams]]
   * [[llSetPrimitiveParams]]
   * [[llGetParcelDetails]]
### Articles
* Detected
   * [Prim Attribute Overloading](https://wiki.secondlife.com/wiki/Prim_Attribute_Overloading)
