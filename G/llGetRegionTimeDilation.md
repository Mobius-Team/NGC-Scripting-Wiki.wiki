# [Function](functions): [[float]] llGetRegionTimeDilation();
Returns a float representing the current physics time dilation of the region, ranging from 0.0 (full dilation / slow) to 1.0 (no dilation / real-world speed).

Time dilation is a method the server uses to cope with simulator lag. Physics and script generated lag can result in time dilation. Time dilation slows script time & execution. When time dilation is zero script execution halts.

### Affects

* Intervals of [sensor](https://wiki.secondlife.com/wiki/sensor) events queued as a result of [[llSensorRepeat]].

It is used as the ratio between the change of script time to that of real world time.

## Caveats
* [Region idling](http://community.secondlife.com/t5/Second-Life-Server/Region-Idling-FAQ/m-p/1535497) lowers a region's framerate when no avatars are currently on or looking into the region. Scripts measuring time dilation with llGetRegionTimeDilation may report significant time dilation if the region is [[idle|llGetEnv]].

## Examples
### Example 1
```LSL
// The beginnings of a region-info script.
string region;
string sim;

default
{
    state_entry()
    {
        llSetTimerEvent(1.0);
    }
    timer()
    {
        string here = llGetRegionName();
        if(region != here)
        {
            sim = llGetSimulatorHostname();
            region = here;
        }
        llSetText(
                "   REGION NAME : " + region + 
              "\n  SIM HOSTNAME : " + sim + 
              "\n TIME DILATION : " + (string)llGetRegionTimeDilation() +
              "\n    REGION FPS : " + (string)llGetRegionFPS(),
            <0,1,0>, 1.0);
    }
}
```

## See Also
### Functions
* [[llGetRegionFPS]]
   * [[llGetTime]]
   * [[llGetAndResetTime]]
