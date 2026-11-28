# [Function](functions): llSetAngularVelocity( [[vector]] initial_omega, [[integer]] is_local );
Sets the angular velocity of a physical object to initial_omega (mass-independent). If local is TRUE, applied in local coordinates; if FALSE, applied in global coordinates. Has no effect on non-physical objects.

   * [[vector]] **initial_omega** – Angular velocity vector to apply (in radians per second).
   * [[integer]] **is_local** – Boolean. If TRUE, initial_omega is treated as a local vector; if FALSE, as a global region vector.

## Examples
Instances :

one regular cube with mass M , and gravity 0 ( to disable the gravity) ; the object is homogenous and with only one prim so, its center of mass is its center of the object and its physical axis of rotation are its local axis  : 

* LlSetAngularVelocity(<0,0,1>, TRUE ) => starts to rotate around its Z local axis with a start value of omega = 1 radian /second , and slows down over time until it won't rotate 

* llApplyRotationalImpulse(<0,0,1>, TRUE ) => starts to rotate around its Z local axis with a start value of omega = 1/M radian /second , and slows down over time until it won't rotate

* llTargetOmega(<0.0,0.0,1.0>, 1.0, 1.0) => if the object is physical , starts to rotate around its Z local axis with a start value of omega = 1 radian / second . It won t slow down over time

## See Also
### Functions
* [[llApplyRotationalImpulse]]
   * [[llSetVelocity]]
