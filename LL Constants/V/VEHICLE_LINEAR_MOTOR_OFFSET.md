# [Constant](constants): [[integer]] VEHICLE_LINEAR_MOTOR_OFFSET = 20;
Vehicle vector parameter specifying the offset from the vehicle's center of mass where the linear motor force is applied.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `20` |
| Used with | [[llSetVehicleVectorParam]] |

## Notes
This could be useful in vehicles where the source of thrust is important, such as a rocket or an air ship. Most vehicles do not need to change this value from the default.

In rockets using this offset gives that very distinctive spiraling out of control.

## See Also
### Functions
* [[llSetVehicleVectorParam]]
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
