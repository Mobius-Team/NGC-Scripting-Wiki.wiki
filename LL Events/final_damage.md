# [Event](events): final_damage( [[integer]] num_detected ){ ; }
![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png)
Triggered after all [[on_damage]] events across all scripts have completed and damage is actively applied to the avatar or distributed among seated avatars. Collision detected functions (llDetected*) and [[llDetectedDamage]] are available.

* [[integer]] **num_detected** – Number of damage events applied to the avatar or task.

## Caveats
* This event is not supported by NGC / OpenSimulator (YEngine).
* The [[llDetectedKey]], [[llDetectedName]] and the other llDetected* functions can be used in this event to get information about what was detected.

## See Also
### Functions
* [[llDetectedDamage]]
### Events
* [[on_death]]
* [[on_damage]]
