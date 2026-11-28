# [Function](functions): llSetForceAndTorque( [[vector]] force, [[vector]] torque, [[integer]] is_local );
Sets both the constant linear force and constant torque acting on a physical object. If local is TRUE, forces are applied in local coordinates; if FALSE, in global coordinates.

   * [[vector]] **force** – Directional linear force vector.
   * [[vector]] **torque** – Torque rotational force vector.
   * [[integer]] **is_local** – Boolean. If TRUE, force and torque are treated as local vectors; if FALSE, as global region vectors.

## Caveats
* If either value is [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR), the function eliminates both forces. Both values must be non-zero for this function to work. (The workaround to this is setting both separately.)

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        llSetForceAndTorque( <0.0,0.0,5.0>, <1.0,0.0,0.0>, FALSE );
    }
}
```

## See Also
### Functions
* [[llSetForce]]
   * [[llSetTorque]]
