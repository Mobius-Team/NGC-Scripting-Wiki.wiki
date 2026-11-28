# [Function](functions): [[string]] llGetRegionName();
Returns a string containing the name of the current region.

## Examples
### Example 1
```LSL
// Say what would be said by "Copy SLURL to clipboard" in the Map of the standard client

string wwGetSLUrl()
{
    string globe = "http://maps.secondlife.com/secondlife";
    string region = llGetRegionName();
    vector pos = llGetPos();
    string posx = (string)llRound(pos.x);
    string posy = (string)llRound(pos.y);
    string posz = (string)llRound(pos.z);
    return (globe + "/" + llEscapeURL(region) +"/" + posx + "/" + posy + "/" + posz);
}

default
{
    state_entry()
    {
        llOwnerSay( wwGetSLUrl() );
    }
}
```

## See Also
### Functions
* [[llRequestSimulatorData]]
   * [[llGetSimulatorHostname]]
   * [[llGetParcelDetails]]
   * [[llEscapeURL]]
