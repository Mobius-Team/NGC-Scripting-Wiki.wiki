# [Function](functions): llSetForce( [[vector]] force, [[integer]] is_local );
Applies a constant linear force to a physical object. If local is TRUE, force is applied relative to local coordinates; if FALSE, applied relative to region coordinates.

   * [[vector]] **force** – Directional force vector to apply.
   * [[integer]] **is_local** – Boolean. If TRUE, force is treated as a local vector; if FALSE, as a global region vector.

Continuous force. [[llApplyImpulse]] has instantaneous push.

## Caveats
Only works on physical objects and attachments (non-physical as well as physical).  Used on an attachment, it will apply the force to the avatar.

## Examples
### Example 1
```LSL
//A simple rocket script. Launches object up when touched. 
//Sit on it for an interesting ride!
default
{
    touch_start(integer i)
    {
        llSetStatus(STATUS_PHYSICS, TRUE);
        llSetForce(<0,0,0x7FFFFFFF>, 0);  //FLY!
    }
}
```

## See Also
### Functions
* [[llSetForceAndTorque]]
   * [[llSetTorque]]
   * [[llApplyImpulse]] – Instantaneous force
