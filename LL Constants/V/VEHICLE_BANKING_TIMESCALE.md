# [Constant](constants): [[integer]] VEHICLE_BANKING_TIMESCALE = 40;
Vehicle float parameter specifying the exponential timescale for the banking behavior to take full effect. This is another way to scale the strength of the banking effect, however it affects the term that is proportional to the difference between what the banking behavior is trying to do, and what the vehicle is actually doing.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `40` |
| Used with | [[llSetVehicleFloatParam]] |

## See Also
### Functions
* [[llSetVehicleFloatParam]]
### Events
* [[changed]] – -->
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
