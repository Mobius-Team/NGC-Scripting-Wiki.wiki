# [Function](functions): [[float]] llGetRegionFPS();
Returns a float representing the average region simulator frames per second (FPS).

## Caveats
* Region FPS is currently capped at 45.0 frames per second, so this function never returns greater than 45.0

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
              "\nTIME DIALATION : " + (string)llGetRegionTimeDilation() +
              "\n    REGION FPS : " + (string)llGetRegionFPS(),
            <0,1,0>, 1.0);
    }
}
```

## See Also
### Functions
* [[llGetSimulatorHostname]] – Gets the hostname of the server
   * [[llGetRegionTimeDilation]] – Gets the region time dilation
