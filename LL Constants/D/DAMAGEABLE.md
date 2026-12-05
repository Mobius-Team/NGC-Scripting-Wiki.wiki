# [Constant](constants): [[integer]] DAMAGEABLE = 0x20;
Identifies objects in the world that can process damage. In [[llDetectedType]], it indicates a damageable agent, or an object containing a script with [[on_damage]] or [[final_damage]] events. Can also filter [[llSensor]]/llSensorRepeat calls.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x20` (32) |
| Used with | [[llSensor]], [[llSensorRepeat]] |

## Caveats
* The sensor will detect nothing if [[DAMAGEABLE]] is used by itself.
   * It should be combined with other constants like [[SCRIPTED]] or [[AGENT]].

## See Also
### Functions
* [[llDetectedType]]
* [[llSensor]]
* [[llSensorRepeat]]
