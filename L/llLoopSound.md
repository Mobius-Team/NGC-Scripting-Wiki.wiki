# [Function](functions): llLoopSound( [[string]] sound, [[float]] volume );
Plays the attached sound looping indefinitely at the specified volume. Only one sound can be attached to a prim at a time; new loops adjust the volume of the currently playing sound without restarting it.

   * [[string]] **sound** – Name of a sound in the prim's inventory, or a UUID.
   * [[float]] **volume** – Volume level to set, between 0.0 (silent) and 1.0 (loud).

## Caveats
* A call to llLoopSound replaces any other sound (so that only one sound can be played at the same time from the same prim, except sounds started with the deprecated [[llSound]] which always plays sound files till the end. An object can play 2 sounds with llLoopSound if the function is called from different prims
* If a second call to loop the same sound at a different volume is made from within the same script NO volume change is made.
   * [[llStopSound]] set just previous to the second call for a new volume allows the volume change with no discernible pause.
* When call made from HUD attachment sound is only heard by agent the task is attached to.

## Examples
### Example 1
```LSL
llLoopSound("ambient.wav", 0.5);
```

## See Also
### Functions
* [[llLoopSoundMaster]] – Plays a sound attached indefinitely.
   * [[llLoopSoundSlave]]
   * [[llStopSound]] – Stops playing a looped sound.
   * [[llPlaySound]] – Plays a sound attached once.
   * [[llTriggerSound]] – Plays a sound unattached.
   * [[llTriggerSoundLimited]]
