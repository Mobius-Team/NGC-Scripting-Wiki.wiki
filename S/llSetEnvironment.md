# [Function](functions): [[integer]] llSetEnvironment( [[vector]] position, [[list]] params );
Overrides the environmental settings at position for a parcel (or region if position is \<-1.0, -1.0, z>) using the parameters in params. Passing an empty params list removes previous overrides.

   * [[vector]] **position** – Position vector in region coordinates to specify the target parcel, or \<-1.0, -1.0, z> for the entire region (where z specifies the sky track, or -1 for all tracks).
   * [[list]] **params** – A list of environmental attributes and values to apply (or empty to clear).

| Value | Constant | Description |
| :--- | :--- | :--- |
| ENV_OK | 1 | The parcel or region will attempt to change the applied environment. |
| ENV_NO_ENVIRONMENT | -3 | There is no environment on this parcel to modify. |
| ENV_INVALID_RULE | -5 | There was an issue with one of the rules. |
| ENV_VALIDATION_FAIL | -6 | Unable to validate values passed. |
| ENV_THROTTLE | -8 | The scripts have exceeded the throttle.  Wait and retry the request. |
| ENV_NO_PERMISSIONS | -9 | The script does not have rights to modify this parcel or region. |

## Caveats
* An environment set locally on the viewer will override any environment set from this function.
* When changing a parcel's environment it must first have had an environment set.
* If the parcel is group-owned, the script must either be deeded to the group, or the script owner must have "Modify environment settings and day cycle" group ability **and** have an active agent in the sim.
* The ENV_OK constant is only present on Lua-enabled sims. On older sims, use it's value of 1 instead

## See Also
### Functions
* [[llGetEnvironment]]
   * [[llSetAgentEnvironment]]
   * [[llReplaceAgentEnvironment]]
   * [[llReplaceEnvironment]]
