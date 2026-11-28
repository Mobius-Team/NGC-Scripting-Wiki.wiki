# [Function](functions): [[key]] llGetOwnerKey( [[key]] id );
Returns the key (UUID) of the owner of the prim specified by id.

   * [[key]] **id** – UUID of the prim in the same region.

## Caveats
* Returns **id** if **id** is not found in the region or is not a prim.
   * Owner information becomes unavailable *immediately* on derez or detach. For example, if a prim chats at derez or detach time, **id** can be returned even inside [listen](https://wiki.secondlife.com/wiki/listen) events of nearby objects. SVC-5095
* Also returns **id** for avatars, use [[llGetAgentSize]] instead to distinguish them from prims that do not exist.
* Returns NULL_KEY if the id passed in is not a valid key

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
    //  listen to anything talking on channel 1
        llListen(1, "", NULL_KEY, "");
    //  Type "/1 " + message (such as "/1 poke") to chat 'message' on channel 1.
    }

    listen(integer channel, string name, key id, string message)
    {
        key ownerOfThisObject = llGetOwner();
        key ownerOfSpeaker = llGetOwnerKey(id);

    //  if whoever is talking is the owner of this object
    //  or if the owner of the object talking is the owner of this object
        if (ownerOfSpeaker == ownerOfThisObject)
        {
            llOwnerSay("'" + name + "' has the same owner as me ^_^");
        }
    }
}
```

## See Also
### Functions
* [[llKey2Name]]
   * [[llRequestAgentData]]
   * [[llGetObjectDetails]] – [OBJECT_OWNER](https://wiki.secondlife.com/wiki/OBJECT_OWNER)
   * [[llGetOwner]]
