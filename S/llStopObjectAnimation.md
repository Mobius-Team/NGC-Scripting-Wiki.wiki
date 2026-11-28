# [Function](functions): llStopObjectAnimation( [[string]] anim );
Stops the specified animation anim (inventory, built-in, or UUID) on the rigged mesh object associated with the current script.

   * [[string]] **anim** – Name of the animation in the prim's inventory, the UUID of the animation, or the built-in animation name.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
    }

    // This assumes that an animation called "MyFancyWalk" is present in the inventory of the current object.
    touch_start(integer total_number)
    {
        llSay(0, "Starting animation");
        llStartObjectAnimation("MyFancyWalk");
    }
    
    touch_end(integer total_number)
    {
        llSay(0, "Stopping animation");
        llStopObjectAnimation("MyFancyWalk");
    }
}
```

## Notes
Animated objects work by associating a skeleton with a linkset containing one or more rigged mesh primitives. When animations are played by a script in any of the prims in the linkset, the skeleton will animate and any rigged meshes in the linkset will move accordingly. A script running in any prim of the linkset can start, stop or query animations using the new commands. The typical usage of these functions is to do all object animation scripting in the root prim of the linkset; in this scenario, the animations and scripts would all be part of the inventory of this prim, and so of the object as a whole. However, if scripts and animations are present in multiple prims of a linkset, it is important to understand that animations are started, stopped and tracked independently in each prim.

## See Also
### Functions
* [[llStartObjectAnimation]] – Start playing an animation in the current object
   * [[llGetObjectAnimationNames]] – List currently playing animations in the current object
