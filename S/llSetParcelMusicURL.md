# [Function](functions): llSetParcelMusicURL( [[string]] url );
Sets the streaming audio (music) URL for the parcel containing the object. The object owner must match the landowner or land group.

   * [[string]] **url** – Streaming audio URL string.

The object owner must also be the land owner. If the land is deeded to a group the object will need to be deeded to the same group for this function to work.

## Caveats
   * This function causes the script to sleep for 2 seconds.

## Examples
### Example 1
```LSL
// This script changes the music URL based on time of day.

integer night = FALSE;
string nighturl = "http://205.188.215.228:8006";
string dayurl = "http://208.122.59.30:7156";

default
{
    state_entry()
    {
        llSetTimerEvent(10);
    }
    
    timer()
    {
        vector pos = llGetSunDirection();
        
        if ((pos.z < -.75) != night)
        {
            night = !night;
            if (night)
            {
                llSetParcelMusicURL(nighturl);
            }
            else
            {
                llSetParcelMusicURL(dayurl);   
            }
        } 
    }
}
```

## See Also
### Functions
* [[llGetParcelMusicURL]] – Gets the music stream URL for the parcel object is on
