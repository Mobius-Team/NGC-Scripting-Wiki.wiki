# [Event](events): at_rot_target( [[integer]] handle, [[rotation]] targetrot, [[rotation]] ourrot ){ ; }
Triggered when the script's rotation (ourrot) comes within a defined angle (error) of the target rotation (targetrot) set by a call to [[llRotTarget]] (which returns the associated handle).

* [[integer]] **handle** – Integer handle returned by the [[llRotTarget]] call.
* [[rotation]] **targetrot** – Target rotation specified in the [[llRotTarget]] call.
* [[rotation]] **ourrot** – Current rotation of the object (similar to [[llGetRot]]).

## Examples
For an example, see [[llRotTarget]]

## See Also
### Functions
* [[llTarget]] – Setup a target position
* [[llTargetRemove]] – Stop a target position
* [[llRotTarget]] – Setup a target rotation
* [[llRotTargetRemove]] – Stop a target rotation
### Events
* [[not_at_rot_target]]
* [[at_target]]
* [[not_at_target]]
