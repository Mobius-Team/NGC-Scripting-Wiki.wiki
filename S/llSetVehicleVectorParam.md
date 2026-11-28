# [Function](functions): llSetVehicleVectorParam( [[integer]] param, [[vector]] vec );
Sets the specified vehicle vector parameter param to vec.

   * [[integer]] **param** – VEHICLE_* vector parameter constant to set.
   * [[vector]] **vec** – Vector value to set.

## Notes
* [VEHICLE_ANGULAR_MOTOR_DIRECTION](https://wiki.secondlife.com/wiki/VEHICLE_ANGULAR_MOTOR_DIRECTION) may conflict with any active [[llTargetOmega]] set in the root prim and prevent vehicle turns.  Call llTargetOmega with a gain of 0 to disable it.

## See Also
### Functions
* llSetVehicleRotationParam – Sets a vehicle rotation parameter
   * llSetVehicleFloatParam – Sets a vehicle float parameter
### Articles
* [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
