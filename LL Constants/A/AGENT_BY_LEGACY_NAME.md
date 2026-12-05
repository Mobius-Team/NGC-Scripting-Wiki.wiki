# [Constant](constants): [[integer]] AGENT_BY_LEGACY_NAME = 0x1;
Used to find agents by legacy name. In [[llDetectedType]], it indicates an avatar. In [[llSensor]] or [[llSensorRepeat]], it searches for avatars by legacy name.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x1` (1) |
| Used with | [[llSensor]], [[llSensorRepeat]] |

## Caveats
There is no avatar whose [[llDetectedType]] is *equal to* 1`()` since there is no avatar who doesn't require the physical calculation, even if they are just standing. Standing agent's type will be equal to 3`(|)`. Sitting agent's type will be equal to 5`(|)`.

## See Also
### Functions
* [[llDetectedType]]
* [[llSensor]]
* [[llSensorRepeat]]
