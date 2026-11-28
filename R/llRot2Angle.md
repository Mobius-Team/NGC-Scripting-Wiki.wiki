# [Function](functions): [[float]] llRot2Angle( [[rotation]] q );
Returns the angle, in radians, that q rotates.

   * [[rotation]] **q** – Rotation to evaluate.

Use in conjunction with [[llRot2Axis]].

To undo use [[llAxisAngle2Rot]].

## Caveats
This always returns a positive angle <= PI radians, that is, it is the unsigned minimum angle. A rotation of 3/2 PI radians (270 degrees) will return an angle of PI / 2 radians, not -PI / 2.

## See Also
### Functions
* [[llAxisAngle2Rot]]
   * [[llRot2Axis]]
   * [[llRot2Up]]
   * [[llRot2Fwd]]
   * [[llRot2Left]]
   * [[llAngleBetween]] – Similar functionality.
