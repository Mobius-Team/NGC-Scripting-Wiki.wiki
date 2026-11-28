# [Function](functions): [[vector]] llGetForce();
Returns a vector representing the constant force currently applied to the object (if the object is physical).

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llSetForce(<0,llFrand(10),0>,FALSE); //Sets the force in a frand of 10 in Y axis.
        llSetTimerEvent(1); //Resets the force every second.
    }
    touch_start(integer total_num)
    {
        llOwnerSay((string)llGetForce()); //Says the force.
    }
    timer()
    {
        llResetScript();
    }
}
```

## See Also
### Functions
* [[llGetOmega]]
   * [[llGetVel]]
   * [[llGetTorque]]
   * [[llGetMass]]
   * [[llGetAccel]]
   * [[llSetForce]]
   * [[llSetTorque]]
   * [[llSetForceAndTorque]]
