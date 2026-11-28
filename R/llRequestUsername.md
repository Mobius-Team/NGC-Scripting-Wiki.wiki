# [Function](functions): [[key]] llRequestUsername( [[key]] id );
Asynchronously requests the unique single-word username of the agent identified by id, triggering a dataserver event. The agent does not need to be online or in the region. Returns a key query handle.

   * [[key]] **id** – UUID of the avatar to query.

If the name has been changed some time in the past, this provides only the current name.

## Caveats
* If you merely wish to show the agent username in the viewer window, it may be more straightforward to use [Viewer URI Name Space](https://wiki.secondlife.com/wiki/Viewer_URI_Name_Space) and avoid a dataserver event, e.g.:
```LSL
llSay(0, "secondlife:///app/agent/" + (string)id + "/username");
```

* This function is throttled. The throttle is undocumented, but as of October 2018 the function appears to support bursts of up to 20 requests and sustained use at an average rate of 1.9 requests per second per owner, per region. (Meaning the throttle applies to all objects in the region with the same owner.) Once tripped, the function fails and says "Too many llRequestUsername requests.  Throttled until average falls." on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL).

## Examples
### Example 1
```LSL
key owner_name_query;
 
default
{
    state_entry()
    {
        owner_name_query = llRequestUsername(llGetOwner());
    }

    dataserver(key queryid, string data)
    {
        if ( owner_name_query == queryid )
        {
            llSay(0, "The username of the owner of this script : " + data);
        }
    }
}
```

## See Also
### Functions
* [[llGetUsername]] – works only for avatars that are present
   * [[llRequestUserKey]] – general way to translate a name to a key
### Events
* [dataserver](https://wiki.secondlife.com/wiki/dataserver)
