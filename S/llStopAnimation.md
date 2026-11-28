# [Function](functions): llStopAnimation( [[string]] anim );
Stops the specified animation anim (inventory, built-in, or UUID) on the avatar who granted the script the PERMISSION_TRIGGER_ANIMATION permission (automatically granted for attached or sat-on objects).

   * [[string]] **anim** – Name of the animation in the prim's inventory, the UUID of the animation, or the built-in animation name.

## Caveats
   * Requires the `PERMISSION_TRIGGER_ANIMATION` permission.
* If the animation to be stopped is the only playing animation (as found via [[llGetAnimationList]]), it will continue to play to its end (if looped it will continue indefinitely)
   * if you must stop a looped animation, playing a single frame non-looped one immediately after stopping it, at low priority, will clear the list.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer detected)
    {
        llRequestPermissions(llDetectedKey(0), PERMISSION_TRIGGER_ANIMATION);
    }
    run_time_permissions(integer perm)
    {
        if (perm & PERMISSION_TRIGGER_ANIMATION)
        {
            llStartAnimation("sit");
            llOwnerSay("animation will end in 5 seconds");
            llSetTimerEvent(5.0);
        }
    }
    timer()
    {
        llSetTimerEvent(0.0);
        llStopAnimation("sit");
    }
}
```

## Notes
```LSL
llStopAnimation(llGetAnimationOverride("Sitting"))
```

## See Also
### Functions
* [[llGetAnimationList]] – Gets a list of playing animations
   * [[llStartAnimation]] – Starts playing an animation
