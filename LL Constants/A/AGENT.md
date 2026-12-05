# [Constant](constants): [[integer]] AGENT = 0x1;
Agents (avatars). In [[llDetectedType]], it indicates an avatar. In [[llSensor]] or [[llSensorRepeat]], it searches for avatars by legacy name (functionally identical to [[AGENT_BY_LEGACY_NAME]], though using [[AGENT_BY_LEGACY_NAME]] is recommended instead).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x1` (1) |
| Used with | [[llSensor]], [[llSensorRepeat]] |

## Caveats
There is no avatar whose [[llDetectedType]] is *equal to* 1([[AGENT]]) since there is no avatar who doesn't require the physical calculation, even if they are just standing. Standing agent's type will be equal to 3([[AGENT]]|[[ACTIVE]]). Sitting agent's type will be equal to 5([[AGENT]]|[[PASSIVE]]).

## See Also
### Functions
* [[llDetectedType]]
* [[llSensor]]
* [[llSensorRepeat]]
