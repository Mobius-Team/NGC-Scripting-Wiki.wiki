# [Function](functions): [[vector]] llGetOmega();
Returns a vector representing the physical rotation (angular velocity) of the object in radians per second.

## Caveats
* Returns the omega of the root if called in a child prim.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llTargetOmega(<0,0,0.5>, 1, 1);
    }

    touch_start(integer total_number)
    {
        vector omega = llGetOmega();
        llSay(0, (string)omega);
    }
}
```

## See Also
### Functions
* [[llGetAccel]]
   * [[llGetVel]]
   * [[llGetForce]] – Gets the objects force
   * [[llGetTorque]]
   * [[llGetMass]]
   * [[llTargetOmega]] – Rotates the object around axis
