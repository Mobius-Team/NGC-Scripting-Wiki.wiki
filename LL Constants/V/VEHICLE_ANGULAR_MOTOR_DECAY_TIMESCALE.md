# [Constant](constants): [[integer]] VEHICLE_ANGULAR_MOTOR_DECAY_TIMESCALE = 35;
Vehicle float parameter specifying the exponential timescale (in seconds) for the angular motor's magnitude and effectiveness to decay toward zero.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `35` |
| Used with | [[llSetVehicleFloatParam]] |

## Caveats
* [[VEHICLE_ANGULAR_MOTOR_DECAY_TIMESCALE]] is capped at 120.0 (which is also the default value)

## See Also
### Functions
* [[llSetVehicleFloatParam]]
### Events
* [[changed]] – -->
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
