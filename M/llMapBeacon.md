# [Function](functions): llMapBeacon( [[string]] region_name, [[vector]] pos, [[list]] options );
Displays an in-world beacon and optionally opens the world map for the avatar touching or wearing the object, centered on region_name with pos highlighted. Only works for attached scripts or during touch events.

   * [[string]] **region_name** – Name of the region where the beacon is displayed.
   * [[vector]] **pos** – Position vector in region coordinates to highlight.
   * [[list]] **options** – A list of options to configure the map beacon.

Requests that a user's viewer set a beacon in the world and optionally opens the world map centered on the specified location.

* [ BEACON_MAP, [[integer]] **open_map**, [[integer]] **focus_map** ]
   * Requests viewer world map behavior. If the first parameter is [TRUE](https://wiki.secondlife.com/wiki/TRUE) the viewer should open the world map. If the second parameter is [TRUE](https://wiki.secondlife.com/wiki/TRUE) this function also requests that the map should receive focus.
      * Note that setting both values to true mimics the behavior of [[llMapDestination]].
      * Also, the focus_map parameter is only meaningful if open_map is [TRUE](https://wiki.secondlife.com/wiki/TRUE)

## Caveats
   * This function causes the script to sleep for 1 second.
* Since this function requests the client to perform a task, there is no way for script to know if it has failed.

## Examples
### Example 1
The following example  mimics the behavior of [[llMapDestination]].

```LSL
default
{
    touch_start(integer total_number)
    {
        llMapBeacon("WindSong", <185,140,29>, [BEACON_MAP, TRUE, TRUE]);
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
* [[llMapDestination]]
