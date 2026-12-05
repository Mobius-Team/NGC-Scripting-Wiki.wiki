# [Function](functions): llPassTouches( [[integer]] pass );
Sets the pass-touches attribute. If pass is TRUE, touch events are passed from child prims to the root; if FALSE (default), they only trigger events in the affected child prim.

* [[integer]] **pass** – A PASS_* flag (e.g., PASS_ALWAYS, PASS_IF_NOT_HANDLED, or PASS_NEVER).

## See Also
### Functions
* [[llPassCollisions]]
### Events
* [[touch_start]]
* [[touch]]
* [[touch_end]]
