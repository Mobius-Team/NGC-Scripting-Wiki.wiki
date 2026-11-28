# [Function](functions): [[string]] llGetSimulatorHostname();
Returns a string containing the hostname of the server machine running the script (e.g., 'sim225.agni.lindenlab.com').

## Caveats
   * This function causes the script to sleep for 10 seconds.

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
### Example 2
```LSL
// llGetEnv now offers an equivalent function without the 10 second delay.
SaySimulatorHostname()
{ 
    llOwnerSay("Simulator Hostname: " + llGetEnv("simulator_hostname") );
}
 
default
{
    on_rez(integer start_param)
    {
        SaySimulatorHostname();
    }
 
    changed(integer iChange)
    {
        if (iChange & (CHANGED_REGION_START|CHANGED_REGION))
            SaySimulatorHostname();
    }
 
    state_entry()
    {
        SaySimulatorHostname();
    }
}
```

## See Also
### Functions
* [[llGetRegionFPS]] – Gets the region FPS
   * [[llGetRegionTimeDilation]] – Gets the region time dilation
   * [[llGetEnv]]("simulator_hostname") – Equivalent function without the script delay
### Articles
* [Simulator IP Addresses](https://wiki.secondlife.com/wiki/Simulator_IP_Addresses)
