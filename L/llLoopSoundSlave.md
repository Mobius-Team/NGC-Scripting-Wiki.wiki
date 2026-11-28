# [Function](functions): llLoopSoundSlave( [[string]] sound, [[float]] volume );
Plays the attached sound looping indefinitely at the specified volume, synchronized to the most audible active Sync Master in range.

   * [[string]] **sound** – Name of a sound in the prim's inventory, or a UUID.
   * [[float]] **volume** – Volume level to set, between 0.0 (silent) and 1.0 (loud).

## Caveats
* As an object can only have a single active sound, llLoopSoundSlave() should be called from a different prim than the one that defined a sync master, otherwise it will remove the master sound, and no sound will be available to sync-to.

## Examples
### Example 1
```LSL
default
{
   state_entry()
   {
      llLoopSoundSlave("sound name",.05);
   }
}
```

## See Also
### Functions
* [[llPlaySound]] – Plays a sound attached once.
   * [[llPlaySoundSlave]]
   * [[llLoopSound]] – Plays a sound attached indefinitely.
   * [[llLoopSoundMaster]]
   * [[llTriggerSound]] – Plays a sound unattached.
   * [[llTriggerSoundLimited]]
