# [Function](functions): llPassCollisions( [[integer]] pass );
Sets the pass-collisions attribute. If pass is TRUE, collision events are passed from child prims to the root; if FALSE (default), they only trigger events in the affected child prim.

   * [[integer]] **pass** – A PASS_* flag (e.g., PASS_ALWAYS, PASS_IF_NOT_HANDLED, or PASS_NEVER).

## See Also
### Functions
* [[llPassTouches]]
   * [[llCollisionFilter]]
   * [[llCollisionSound]]
   * [[llCollisionSprite]]
   * [[llVolumeDetect]]
### Events
* [collision_start](https://wiki.secondlife.com/wiki/collision_start)
   * [collision](https://wiki.secondlife.com/wiki/collision)
   * [collision_end](https://wiki.secondlife.com/wiki/collision_end)
