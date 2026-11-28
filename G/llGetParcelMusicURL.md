# [Function](functions): [[string]] llGetParcelMusicURL();
Returns a string containing the parcel's streaming music (audio) URL. The object owner must also be the land owner (or share the same group deeding).

The object owner must also be the land owner. If the land is deeded to a group the object will need to be deeded to the same group for this function to work.

## Examples
### Example 1
```LSL
string parcel_music_url()
{
    string parcelMusicURL = llGetParcelMusicURL();

    if (parcelMusicURL != "")
        return parcelMusicURL;
//  else
        return "Sorry, could not retrieve parcel's music URL.\n"
            + "You'll either need to be the land owner or able to deed me.";

}

default
{
    touch_start(integer num_detected)
    {
        // PUBLIC_CHANNEL has the integer value 0
        llSay(PUBLIC_CHANNEL, parcel_music_url() );
    }
}
```

## See Also
### Functions
* [[llSetParcelMusicURL]] – Sets the music stream URL for the parcel object is on
