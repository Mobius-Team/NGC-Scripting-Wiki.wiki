# [Function](functions): llLinkSetSoundRadius( [[integer]] link, [[float]] radius );
Limits the audibility radius of attached and triggered scripted sounds to distance radius (in meters) around the linked prim link.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[float]] **radius** – Maximum distance in meters at which the sounds can be heard.

## Caveats
* This function is a prim property, thus will survive script resets.
* Has no effect on [[llTriggerSound]] or llLinkPlaySound in triggered mode. Sounds will play regardless of camera position.
   * [[llTriggerSoundLimited]] can be used instead for a similar effect but the function depends on **avatar** position, not camera position.
* When used with llPlaySound or llLinkPlaySound in non-looped mode, the sound will be played from the beginning only once, when the observer's camera enters the radius for the first time. This can happen significantly later than a one-off sound was actually played.
* With llLoopSound or llLinkPlaySound in looped mode, the sound will be played from the beginning every time the observer's camera enters the radius.

## Examples
### Example 1
Enable sound cutoff at 4 meters.

```LSL
llSetSoundRadius(4); //Enable sound cutoff at 4 meters.
```
### Example 2
Disable sound cutoff.

```LSL
llSetSoundRadius(0); //Disable sound cutoff.
```

## Notes
Pass 0 to this function to disable it.

## See Also
### Functions
* [[llTriggerSoundLimited]]
