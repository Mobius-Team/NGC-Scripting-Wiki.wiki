# [Constant](constants): [[integer]] VEHICLE_ANGULAR_MOTOR_DIRECTION = 19;
Vehicle vector parameter specifying the direction and magnitude of the angular velocity (in radians per second) that the vehicle's angular motor attempts to achieve.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `19` |
| Used with | [[llSetVehicleVectorParam]] |

## Caveats
* [[VEHICLE_ANGULAR_MOTOR_DIRECTION]] magnitude is capped at 4 * PI (2 revolutions per second total)

## See Also
### Functions
* [[llSetVehicleVectorParam]]
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
