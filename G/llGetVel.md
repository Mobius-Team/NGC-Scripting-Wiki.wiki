# [Function](functions): [[vector]] llGetVel();
Returns a vector representing the velocity of the object (in meters per second) relative to the global region coordinates. For physical objects, returns the velocity of its center of mass.

Speed is the magnitude of the velocity. Speed is measured in meter per second.

Velocity reported is relative to the [global coordinate frame](https://wiki.secondlife.com/wiki/Viewer_coordinate_frames#Global) (the object rotation has no affect on this functions output).

For physic objects , velocity is the velocity of its center of mass [[llGetCenterOfMass]] . ( When the object has some torque and has not force , position of the object moves ( it turns )  , but its center of mass is unchanged , so the velocity is null )

## Examples
### Example 1
```LSL
//A very simple (and not very effective) way of keeping a physical object in place.
//If you ever want to actually stop an object, use llMoveToTarget(llGetPos(), .1)

default
{
    state_entry()
    {
        vector spd;
        {
            @loop;
            if (llVecMag(spd = llGetVel()) > .001)
            { //We're accelerating...
                llApplyImpulse(-spd, 0); //Slow us down.
            }
        jump loop;
        }
    }
}//Written by Xaviar Czervik
```

## Notes
To get the velocity relative the local frame (the direction the object is pointing), divide the output of this function by that of its rotation.

```LSL
vector local_vel = llGetVel() / llGetRot()
```

## See Also
### Functions
* [[llGetAccel]]
   * [[llGetOmega]]
   * [[llGetForce]] – Gets the objects force
   * [[llGetTorque]]
   * [[llGetMass]]
