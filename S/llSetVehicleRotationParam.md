# [Function](functions): llSetVehicleRotationParam( [[integer]] param, [[rotation]] rot );
Sets the specified vehicle rotation parameter param to rot.

   * [[integer]] **param** – VEHICLE_* rotation parameter constant to set.
   * [[rotation]] **rot** – Rotation value to set.

## Examples
The reference frame can be computed and set in two steps:
1. Place the vehicle with front facing east(red arrow) and with left side facing north(green arrow)
1. [[llSetVehicleRotationParam]]( [VEHICLE_REFERENCE_FRAME](https://wiki.secondlife.com/wiki/VEHICLE_REFERENCE_FRAME), [ZERO_ROTATION](https://wiki.secondlife.com/wiki/ZERO_ROTATION) / [[llGetRootRotation]]());

## See Also
### Functions
* llSetVehicleFloatParam – Sets a vehicle float parameter
   * llSetVehicleVectorParam – Sets a vehicle vector parmeter
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
