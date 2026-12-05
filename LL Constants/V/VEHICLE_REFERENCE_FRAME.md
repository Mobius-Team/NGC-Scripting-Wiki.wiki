# [Constant](constants): [[integer]] VEHICLE_REFERENCE_FRAME = 44;
Vehicle rotation parameter setting the orientation of the vehicle's preferred axes of motion (at, left, up) relative to its local geometric frame (x, y, z).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `44` |
| Used with | [[llSetVehicleRotationParam]] |

## Examples
The rotation for the reference frame can be found in two steps:
1. Place the vehicle with front facing east(red arrow) and with left side facing north(green arrow)
1. now: [[rotation]] refFrame = [[ZERO_ROTATION]] / [[llGetRootRotation]]();

## See Also
### Functions
* [[llSetVehicleRotationParam]]
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
