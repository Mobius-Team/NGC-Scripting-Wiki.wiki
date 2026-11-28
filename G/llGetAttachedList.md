# [Function](functions): [[list]] llGetAttachedList( [[key]] avatar );
Returns a list of object keys (UUIDs) worn by the specified avatar, in the order they were attached. HUDs are not included because they are neither public nor visible. Returns a list containing an error message string on failure.

   * [[key]] **avatar** – UUID of the avatar in the same region.

By design HUD attachment keys are not reported by this function.

If avatar is a child agent, ["NOT ON REGION"] is returned.

If avatar is not a main agent and not a child agent or not an agent at all, ["NOT FOUND"] is returned.

## Caveats
When an avatar first arrives in a region, there is a brief period when their attachments are not yet fully rezzed or added.  During this time, those attachments will not appear in the results.

## Examples
### Example 1
```LSL
// Touch to list all attachments

default
{
    touch_start(integer total_number)
    {
        list AttachedNames;
        list AttachedUUIDs = llGetAttachedList(llDetectedKey(0));
        integer i;
        while (i < llGetListLength(AttachedUUIDs) )
        {
            list temp = llGetObjectDetails(llList2Key(AttachedUUIDs,i),[OBJECT_NAME]);
            AttachedNames += [llList2String(temp,0)];
            ++i;
        }
        llSay(PUBLIC_CHANNEL,"\n" + llDumpList2String(AttachedNames,"\n"));
    }
}
```

## See Also
### Functions
* [[llGetAttached]]
   * [[llGetAttachedListFiltered]]
   * [[llAttachToAvatar]]
   * [[llDetachFromAvatar]]
   * [[llAttachToAvatar]]
   * [[llGetObjectDetails]] – [OBJECT_ATTACHED_POINT](https://wiki.secondlife.com/wiki/OBJECT_ATTACHED_POINT)
### Events
* [attach](https://wiki.secondlife.com/wiki/attach)
