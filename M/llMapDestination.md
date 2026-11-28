# [Function](functions): llMapDestination( [[string]] simname, [[vector]] pos, [[vector]] look_at );
Opens the world map for the avatar touching or wearing the object, centered on simname with pos highlighted. Only works for attached scripts or during touch events. Note: look_at currently has no effect.

   * [[string]] **simname** – Name of the target simulator region.
   * [[vector]] **pos** – Position vector in region coordinates to highlight.
   * [[vector]] **look_at** – Position in local coordinates (currently unused/ignored).

(NOTE: **look_at** currently does nothing)

## Caveats
   * This function causes the script to sleep for 1 second.
* if **simname** is omitted or invalid, the map will open centered on object, but **pos** will not be highlighted. Since this function requests the client to perform a task, there is no way for script to know if it has failed.

## Examples
### Example 1
```LSL
string simName = "Help Island Public";
vector tpDest = <128.0, 128.0, 24.0>;
vector lookAt = ZERO_VECTOR;

default
{
    state_entry()
    {
        // set white, opaque floattext with teleport destination
        llSetText("click to teleport\nto '" + simName + "'", <1.0, 1.0, 1.0>, (float)TRUE);
    }

    touch_start(integer num_detected)
    {
        key id = llDetectedKey(0);

        string oldSlurlPrefix = "http://slurl.com/secondlife/";
        string newSlurlPrefix = "http://maps.secondlife.com/secondlife/";
        string slurlSuffix = llEscapeURL(simName)
            + "/" + (string)llRound(tpDest.x)
            + "/" + (string)llRound(tpDest.y)
            + "/" + (string)llRound(tpDest.z);

        llInstantMessage(id, oldSlurlPrefix + slurlSuffix);
        llInstantMessage(id, newSlurlPrefix + slurlSuffix);

        llMapDestination(simName, tpDest, lookAt);
    }
}
```

## Notes
* **pos** will work with [Region](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Region) coordinates not inside **simname**. (like those returned by [[llRequestInventoryData]])
* if called from non touch events, it only works for the owner.
* if called from touch, it may only work for the first or last touch in the event queue (example: Mono)
* if called inside an [attachment](https://wiki.secondlife.com/wiki/attachment), it only works for the owner.

## See Also
### Functions
* [[llRequestInventoryData]]
   * [[llMapBeacon]]
