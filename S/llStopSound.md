# [Function](functions): llStopSound();
Stops playback of the currently playing attached sound.

## Caveats
* There is no way to stop a specific sound.
* In a linked set use [[llLinkStopSound]] to stop sound in a specific prim.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llLoopSound("string soundname if in object inventory or UUID", 1.0);
    }
    touch_start(integer total_number)
    {
        llStopSound();//As if by magic the sound stops!!
    }
}
```

## See Also
### Functions
* [[llSound]] – This function has been deprecated, please use [[llPlaySound]] instead.
   * [[llPlaySound]]
   * [[llPlaySoundSlave]]
   * [[llLoopSound]]
   * [[llLoopSoundMaster]]
   * [[llLoopSoundSlave]]
