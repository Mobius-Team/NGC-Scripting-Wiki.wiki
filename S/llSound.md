# [Function](functions): llSound( [[string]] sound, [[float]] volume, [[integer]] queue, [[integer]] loop );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated (use [[llPlaySound]] instead). Plays the specified sound at volume, with options to loop or queue the sound.

   * [[string]] **sound** – Name of a sound in the prim's inventory, or a UUID.
   * [[float]] **volume** – Volume level to set, between 0.0 (silent) and 1.0 (loud).
   * [[integer]] **queue** – Boolean. If TRUE, queues the sound; if FALSE, interrupts the currently playing sound.
   * [[integer]] **loop** – Boolean. If TRUE, loops the sound.

## Caveats
   * This function is deprecated; use [[llPlaySound]] instead.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSound("sound",1.0,TRUE,FALSE);
        //Plays the sound once.
    }
}
```
