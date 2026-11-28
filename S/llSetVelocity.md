# [Function](functions): llSetVelocity( [[vector]] velocity, [[integer]] is_local );
Sets the linear velocity of a physical object to velocity. If local is TRUE, velocity is treated as a local directional vector; if FALSE, as a global region directional vector. Has no effect on non-physical objects.

   * [[vector]] **velocity** – Linear velocity vector to apply (in meters per second).
   * [[integer]] **is_local** – Boolean. If TRUE, velocity is treated as a local directional vector; if FALSE, as a global region vector.

Instantaneous velocity not dependent on object energy or mass.

## See Also
### Functions
* [[llSetAngularVelocity]]
   * [[llApplyImpulse]]
