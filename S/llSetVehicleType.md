# [Function](functions): llSetVehicleType( [[integer]] type );
Sets the vehicle physics preset type to one of the default vehicle types.

   * [[integer]] **type** – VEHICLE_TYPE_* constant to set.

## Caveats
Scripted Vehicles can have a maximum Physics weight of 32.0 Above that the function will fail with a warning on the Debug Channel.

## Examples
### Example 1
```LSL
llSetVehicleType(VEHICLE_TYPE_BALLOON);
```

## See Also
### Articles
The [Linden Vehicle Tutorial](https://wiki.secondlife.com/wiki/Linden_Vehicle_Tutorial)
