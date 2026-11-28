# [Function](functions): [[key]] llDetectedOwner( [[integer]] number );
Returns the key (UUID) of the owner of the detected object specified by number. Returns an invalid key if number is not a valid index.

   * [[integer]] **number** – Index of the detection information.

Returns an empty key if **number** does not relate to a valid sensed object

## Examples
### Example 1
```LSL
default
{
    collision_start(integer num_detected)
    {
        string output =
            "\nkey of colliding object's owner ... or the colliding avatar: " + (string)llDetectedOwner(0)
            + "\nkey of this object's owner: " + (string)llGetOwner()
            + "\nname of colliding object/avatar: " + llDetectedName(0)
            + "\nkey of colliding object/avatar: " + (string)llDetectedKey(0)
            + "\nkey of the prim containing this script: " + (string)llGetKey()
            + "\nkey of this object's root prim: " + (string)llGetLinkKey(LINK_ROOT);        
        llSay(0, output);
    }
}
```

## Notes
If the [[detected type|llDetectedType]] is an [avatar](https://wiki.secondlife.com/wiki/AGENT_BY_LEGACY_NAME) the key of that avatar is returned. Avatars are owned by themselves. [[llGetOwnerKey]] works the same way with regards to avatar UUIDs.

## See Also
### Functions
* [[llGetOwnerKey]] – llGetOwnerKey(llDetectedKey(number)) is the same as llDetectedOwner(number) only if the detected object is in the same region.
   * [[llGetOwner]]
