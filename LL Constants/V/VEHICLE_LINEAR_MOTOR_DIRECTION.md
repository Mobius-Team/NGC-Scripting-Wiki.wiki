# [Constant](constants): [[integer]] VEHICLE_LINEAR_MOTOR_DIRECTION = 18;
Vehicle vector parameter specifying the direction and magnitude of the linear velocity (range [0, 30] m/s) that the vehicle's linear motor attempts to achieve.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `18` |
| Used with | [[llSetVehicleVectorParam]] |

## Caveats
* [[VEHICLE_LINEAR_MOTOR_DECAY_TIMESCALE]] magnitude is capped at 30.0

## See Also
### Functions
* [[llSetVehicleVectorParam]]
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
