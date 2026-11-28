# [Function](functions): [[list]] llGetPhysicsMaterial();
Returns a list of the format [float gravity_multiplier, float restitution, float friction, float density] detailing the physical characteristics of the object.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        list params = llGetPhysicsMaterial();
        llOwnerSay(
            "\nGravity multiplier: " + (string)llList2Float(params, 0) +
            "\nRestitution: " + (string)llList2Float(params, 1) +
            "\nFriction: " + (string)llList2Float(params, 2) +
            "\nDensity: " + (string)llList2Float(params, 3) + "kg/m^3"
        );
    }
}
```

## See Also
### Functions
* [[llSetPhysicsMaterial]]
### Constants
* [PRIM_MATERIAL](https://wiki.secondlife.com/wiki/PRIM_MATERIAL)
