# [Function](functions): [[rotation]] llAxisAngle2Rot( [[vector]] axis, [[float]] angle );
Returns the rotation that rotates angle radians around the axis vector.

   * [[vector]] **axis** – Axis vector to rotate around.
   * [[float]] **angle** – Angle to rotate, in radians.

**axis** need not be [[normalized|llVecNorm]], only the direction is important.                       

**angle** need to be between the value 0\<angle\<PI (higher values than PI lead to 2*PI-angle)
, because a rotation is not really a rotation (it is more of a rigid motion/mirroring) 
,the final destination is the rotation. 
(in other words: it doesn't matter wether you rotate left by 90 degrees or right by 270 degrees it will return the same rotation)

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        vector axis = <0.0, 0.0, 1.0>;
        float angle = 90.0 * DEG_TO_RAD;
        rotation rot = llAxisAngle2Rot(axis, angle);
        vector euler = llRot2Euler(rot) * RAD_TO_DEG;

        llOwnerSay((string) euler);
        //Says <0.0, 0.0, 90.0> since it is rotating 90 degrees on the Z axis caused by the 1.0 placed in the Z vector spot. 
    }
}
```

## See Also
### Functions
* [[llRot2Angle]]
   * [[llRot2Axis]]
