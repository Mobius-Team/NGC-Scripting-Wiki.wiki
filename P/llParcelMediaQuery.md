# [Function](functions): [[list]] llParcelMediaQuery( [[list]] query );
Queries the media properties of the parcel containing the script, returning a list of values in the order requested by query. Only works if the object is owned by the landowner or deeded to the land's group.

   * [[list]] **query** – A list of PARCEL_MEDIA_COMMAND_* attributes to query.

## Caveats
   * This function causes the script to sleep for 2 seconds.
* This script's object must be owned by the landowner or the function will silently fail.
* If the script's object is over group owned land, then the object must be deeded to **that** group.

## Examples
### Example 1
```LSL
//-- quick function to tell you the URL of the Media the Parcel is set for
default{
  touch_start( integer vIntNull ){ //-- named null because we're ignoring it
    llSay( 0, "The Media URL is\n" + (string)llParcelMediaQuery( (list)PARCEL_MEDIA_COMMAND_URL ) );
  }
}
```

## See Also
### Functions
* [[llParcelMediaCommandList]]
