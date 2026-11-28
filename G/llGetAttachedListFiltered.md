# [Function](functions): [[list]] llGetAttachedListFiltered( [[key]] avatar, [[list]] options );
Returns a list of object keys (UUIDs) worn by the specified avatar, in the order they were attached, filtered by options. Returns a list containing an error message string on failure.

   * [[key]] **avatar** – UUID of the avatar in the same region.
   * [[list]] **options** – A list of options to filter the returned attachments.

Returns a list of attachments on the avatar. 

By default this function will return all attachments on all attachment points. A script may specify multiple [FILTER_INCLUDE](https://wiki.secondlife.com/wiki/FILTER_INCLUDE) options which will limit the returned attachments to only those listed. 

If the script specifies the [FILTER_FLAGS](https://wiki.secondlife.com/wiki/FILTER_FLAGS) option with [FILTER_FLAG_HUDS](https://wiki.secondlife.com/wiki/FILTER_FLAG_HUDS) this function will include any attached HUDs if the following conditions are met:
* The script must be compiled with an experience
* The experience must be active in the region 
* The avatar must have accepted the experience
* The HUD must include at least one script that was also compiled with the same experience.

If avatar is a child agent, ["NOT ON REGION"] is returned.

If avatar is not a main agent and not a child agent or not an agent at all, ["NOT FOUND"] is returned.

## Caveats
When an avatar first arrives in a region, there is a brief period when their attachments are not yet fully rezzed or added.  During this time, those attachments will not appear in the results.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        list attachments = llGetAttachedListFiltered(llGetOwner(), [FILTER_INCLUDE, ATTACH_RHAND]);

        // Object UUIDs:
        llOwnerSay(llList2CSV(attachments));

        // Object names:
        integer i;
        integer max = llGetListLength(attachments);
        for (i = 0; i < max; ++i)
        {
            string name = llList2String(attachments, i);
            llOwnerSay(llKey2Name(name));
        }
    }
}
```

## See Also
### Functions
* [[llGetAttachedList]]
   * [[llGetAttached]]
   * [[llGetAttachedList]]
   * [[llAttachToAvatar]]
   * [[llDetachFromAvatar]]
   * [[llAttachToAvatar]]
   * [[llGetObjectDetails]] – [OBJECT_ATTACHED_POINT](https://wiki.secondlife.com/wiki/OBJECT_ATTACHED_POINT)
### Events
* [attach](https://wiki.secondlife.com/wiki/attach)
