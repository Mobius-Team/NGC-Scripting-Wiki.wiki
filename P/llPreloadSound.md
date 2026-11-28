# [Function](functions): llPreloadSound( [[string]] sound );
Causes nearby viewers in range to preload the specified sound from the object's inventory to prevent playback delays.

   * [[string]] **sound** – Name of the sound in the prim's inventory, or a UUID.

## Caveats
   * This function causes the script to sleep for 1 second.

## Examples
### Example 1
```LSL
//Will preload a sound when rezzed, then play it when 'touched'.
string sound = "name or uuid";//sound in inventory or UUID of a sound.

default
{
    on_rez(integer start_param)
    {
        llSetText("Preloading....",<1,0,0>,1);
        llPreloadSound(sound);
        llSetText("Touch To Play",<1,1,1>,1);
    }
    touch_start(integer num_detected)
    {
        llPlaySound(sound, 1.0);
    }
}
```
