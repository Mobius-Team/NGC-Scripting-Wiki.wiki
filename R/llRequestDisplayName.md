# [Function](functions): [[key]] llRequestDisplayName( [[key]] id );
Asynchronously requests the display name of the agent specified by id, triggering a dataserver event with the results. The agent does not need to be online or in the region. Returns a key query handle.

   * [[key]] **id** – UUID of the avatar to query.

## Caveats
* If the request fails for any reason, there will be no error notice or dataserver event. You may use a timer to check for stale requests.
* If you merely wish to show the agent display name in the viewer window, it may be more straightforward to use [Viewer URI Name Space](https://wiki.secondlife.com/wiki/Viewer_URI_Name_Space) and avoid a dataserver event, e.g.: 
```LSL
llSay(0, "secondlife:///app/agent/" + (string)id + "/displayname");
```

## Examples
### Example 1
```LSL
key owner_key;
key owner_name_query;
string owner_display_name;

default
{
    state_entry()
    {
        owner_key = llGetOwner();
        owner_name_query = llRequestDisplayName(owner_key);
    }
    dataserver(key queryid, string data)
    {
        if ( owner_name_query == queryid )
        {
            owner_display_name = data;
            llSay(0, "The display name of the owner of this script : " + owner_display_name );
        }
    }
}
```

## See Also
### Functions
* [[llGetDisplayName]]
   * [[llRequestUsername]]
### Events
* [dataserver](https://wiki.secondlife.com/wiki/dataserver)
