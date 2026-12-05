# [Constant](constants): [[integer]] VEHICLE_FLAG_HOVER_UP_ONLY = 0x20;
Vehicle flag preventing hover from pushing downward, allowing hovering vehicles to jump or fly above their designated hover height.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x20` (32) |
| Used with | [[llRemoveVehicleFlags]], [[llSetVehicleFlags]] |

## Caveats
* When used with non-zero [[VEHICLE_HOVER_HEIGHT]] and [[VEHICLE_BUOYANCY]] then the buoyancy effect will be disabled when the vehicle's (root prim) position is higher than its hover height.
   * This has been confirmed to be a misfeature.

## See Also
### Functions
* [[llSetVehicleFlags]]
* [[llRemoveVehicleFlags]]
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
