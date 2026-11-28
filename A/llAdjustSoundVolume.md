# [Function](functions): llAdjustSoundVolume( [[float]] volume );
Adjusts the volume of the currently playing attached sound (has no effect on sounds started with [[llTriggerSound]]).

   * [[float]] **volume** – Volume level to set, between 0.0 (silent) and 1.0 (loud).

## Caveats
   * This function causes the script to sleep for 0.1 seconds.
Not work [[llTriggerSound]] and [[llCollisionSound]]

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llListen(42, "", llGetOwner(), "");
    }

    listen(integer chan, string name, key id, string msg)
    {
        float value = (float)msg;
        llAdjustSoundVolume(value);
        llOwnerSay("Volume set to: " + (string)value + " of 1.0");
    }
}
```
### Example 2
```LSL
default
{
    collision_start(integer p)
    {
        llPlaySound("5df2e97f-d3ab-9a80-7063-69007470a182", 1.0);
        llAdjustSoundVolume(1.0);
        llSetTimerEvent(0.2); //In 0.2 seconds, will reduce the volume of the currently playing audio.
    }
    timer(){
        llAdjustSoundVolume(0.1);
        llSetTimerEvent(0.0);
    }
}
```

## See Also
### Functions
* [[llLinkPlaySound]]
   * [[llLinkSetSoundQueueing]]
   * [[llLinkSetSoundRadius]]
   * [[llLinkStopSound]]
   * [[llLoopSound]]
   * [[llLoopSoundMaster]]
   * [[llLoopSoundSlave]]
   * [[llPlaySound]]
   * [[llPlaySoundSlave]]
   * [[llPreloadSound]]
   * [[llSetSoundQueueing]]
   * [[llSetSoundRadius]]
   * [[llSound]]
   * [[llSoundPreload]]
   * [[llStopSound]]
   * [[llTriggerSound]]
   * [[llTriggerSoundLimited]]
