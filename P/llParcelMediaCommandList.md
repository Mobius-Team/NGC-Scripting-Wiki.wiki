# [Function](functions): llParcelMediaCommandList( [[list]] commandList );
Controls the playback of movies and other multimedia resources on a parcel or for an agent, using the PARCEL_MEDIA_COMMAND_* settings specified in commandList.

   * [[list]] **commandList** – A list containing integer PARCEL_MEDIA_COMMAND_* flags and their corresponding parameters.

## Caveats
   * This function causes the script to sleep for 2 seconds.
* This script's object must be owned by the landowner or the function will silently fail.
* If the script's object is over group owned land, then the object must be deeded to **that** group.
* If the [PARCEL_MEDIA_COMMAND_URL](https://wiki.secondlife.com/wiki/PARCEL_MEDIA_COMMAND_URL) value is greater than 254 characters, the command will silently fail.
* If using [PARCEL_MEDIA_COMMAND_URL](https://wiki.secondlife.com/wiki/PARCEL_MEDIA_COMMAND_URL) and [PARCEL_MEDIA_COMMAND_AGENT](https://wiki.secondlife.com/wiki/PARCEL_MEDIA_COMMAND_AGENT), make sure the *Media URL* in the *About Land ...* dialog is unset. See SVC-4478.

## Examples
### Example 1
```LSL
key myTexture = llGetTexture(0);
llParcelMediaCommandList([PARCEL_MEDIA_COMMAND_TEXTURE,myTexture,PARCEL_MEDIA_COMMAND_PLAY]);
```

## See Also
### Functions
* llParcelMediaQuery
   * llSetTextureAnim
   * llSetTexture
