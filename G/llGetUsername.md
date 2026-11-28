# [Function](functions): [[string]] llGetUsername( [[key]] id );
Returns a string representing the unique username of the avatar specified by id if they are connected to the region or cached; returns an empty string otherwise (use [[llRequestUsername]] if the avatar is absent).

   * [[key]] **id** – UUID of the avatar in the same region or otherwise known to the region.

**id** must specify a valid avatar key, present in or otherwise known to the sim in which the script is running, otherwise an empty string is returned. This function will still return a valid username if the avatar is a child agent of the sim (i.e., in an adjacent sim, but presently able to see into the one the script is in), or for a short period after the avatar leaves the sim (specifically, when the client completely disconnects from the sim, either as a main or child agent).

**Note:** If the avatar's lastname is "Resident", only the firstname will be returned. "joe" not "joe.resident".

## Caveats
* To get around the "avatar must be present" limitation, you can use the [[llRequestUsername]] function and the [dataserver](https://wiki.secondlife.com/wiki/dataserver) event to obtain the avatar's username from a key.
* There is no opposite function (llUsername2Key) available. For Name2Key services see [[llKey2Name]].
* "" can be returned if the region is unable to resolve the username. This can happen even if the avatar is present and display names are enabled on the region. Do not rely on this function to verify avatar presence.
* If you merely wish to show the agent username in the viewer window, it may be more straightforward to use [Viewer URI Name Space](https://wiki.secondlife.com/wiki/Viewer_URI_Name_Space), e.g.:
```LSL
llSay(0, "secondlife:///app/agent/" + (string)id + "/username");
```

## Examples
### Example 1
```LSL
// Best viewed in Chat History (ctrl-h)
default
{
    collision_start(integer a)//Announce who collided
    {
        llSay(0, "llGetDisplayName: " + llGetDisplayName(llDetectedKey(0)) +
               "\nllGetUsername: " + llGetUsername(llDetectedKey(0)));
    }
    touch_start(integer a)
    {
        llSay(0,"llGetDisplayName: " + llGetDisplayName(llDetectedKey(0)) +
               "\nllGetUsername: " + llGetUsername(llDetectedKey(0)));
    }
}
```

## See Also
### Functions
* [[llGetDisplayName]]
   * [[llRequestUsername]] – Uses the [dataserver](https://wiki.secondlife.com/wiki/dataserver) to request avatar information
