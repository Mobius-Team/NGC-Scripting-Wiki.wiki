# [Function](functions): llSetTorque( [[vector]] torque, [[integer]] is_local );
Applies a constant torque rotational force to a physical object. If local is TRUE, torque is applied in local coordinates; if FALSE, applied in global coordinates.

   * [[vector]] **torque** – Torque rotational force vector.
   * [[integer]] **is_local** – Boolean. If TRUE, torque is treated as a local vector; if FALSE, as a global region vector.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        llSetTorque(<0,10,0>,1);
                   //X  Y Z  Local
    }
}
```

## See Also
### Functions
* [[llSetForceAndTorque]]
   * [[llSetForce]]
