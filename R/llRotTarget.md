# [Function](functions): [[integer]] llRotTarget( [[rotation]] rot, [[float]] error );
Registers the rotation rot with a leeway tolerance error (in radians) as a target, triggering at_rot_target and not_at_rot_target events. Returns an integer handle to unregister the target via [[llRotTargetRemove]].

   * [[rotation]] **rot** – Target rotation to track.
   * [[float]] **error** – Tolerance angle in radians defining when the target rotation is considered reached.

A similar function exists for positions: [[llTarget]]

This function does not rotate the object, to do that use [[llSetRot]], [[llRotLookAt]] or [[llLookAt]].

## Examples
### Example 1
```LSL
vector standrot = <0.0, 0.0, 0.0>;
vector fliprot = <45.0, 0.0, 0.0>;

// simple two-state rot target detection and rotation by Hypatia Callisto
// works, to detect a rotation target. An example I wrote
// since there is almost zilch for clean examples for 
// at_rot_target, not_at_rot_target, llRotTarget, llRotTargetRemove

integer rottarget;

default
{

    state_entry(){ 
        rottarget = llRotTarget(llEuler2Rot(fliprot*DEG_TO_RAD), 0.1);
        llSetPrimitiveParams ([PRIM_ROTATION, llEuler2Rot(standrot*DEG_TO_RAD)]); // rotate to starting point
    }

    not_at_rot_target()
    { 
        llRotTargetRemove( rottarget );
        llOwnerSay("not there"); //not at target
    }
        
    touch_start (integer total_number)
    {
        state rotatestate; // change to state for new position
    }
}
             
      
state rotatestate 
{ 
    state_entry(){ 
        rottarget = llRotTarget(llEuler2Rot(fliprot*DEG_TO_RAD), 0.1);
        llSetPrimitiveParams ([PRIM_ROTATION, llEuler2Rot(fliprot*DEG_TO_RAD)]); // rotate to new point
    }
    
    at_rot_target(integer tnum, rotation targetrot, rotation ourrot)
    { 
        llRotTargetRemove( rottarget );
        llOwnerSay("there"); //reached the target
    }

    touch_start(integer touched){ 
        state default; 
    }
    
}
```

## See Also
### Functions
* [[llRotTargetRemove]] – Cancel a target rotation
   * [[llTarget]] – Register a target position
   * [[llTargetRemove]] – Cancel a target position
### Events
* [at_rot_target](https://wiki.secondlife.com/wiki/at_rot_target) [not_at_rot_target](https://wiki.secondlife.com/wiki/not_at_rot_target) – rotational target events
   * [at_target](https://wiki.secondlife.com/wiki/at_target) [not_at_target](https://wiki.secondlife.com/wiki/not_at_target) – positional target events
