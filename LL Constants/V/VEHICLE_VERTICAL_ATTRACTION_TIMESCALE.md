# [Constant](constants): [[integer]] VEHICLE_VERTICAL_ATTRACTION_TIMESCALE = 37;
Vehicle float parameter specifying the exponential timescale (in seconds) for the vehicle to rotate and align its local Z-axis (up) with the world Z-axis (vertical).

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `37` |
| Used with | [[llSetVehicleFloatParam]] |

## Notes
* setting [[VEHICLE_VERTICAL_ATTRACTION_TIMESCALE]]  greater than 300.0 disables it.

## See Also
### Functions
* [[llSetVehicleFloatParam]]
### Events
* [[changed]] – -->
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
