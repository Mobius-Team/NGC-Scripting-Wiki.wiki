# [Function](functions): [[vector]] llGetAccel();
Returns a vector representing the acceleration of the object in the region's frame of reference.

## Caveats
* Returns [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR) in attachments regardless of the avatar's acceleration.
* Returns [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR) in child prims regardless of the linkset's acceleration.

## Examples
### Example 1
```LSL
//A very simple (and not very effective) way of keeping a physical object in place.
//If the object is moving when the script is put in the object, then the object will continue to move, so long as it doesn't accelerate. 
//If you ever want to actually stop an object, use llMoveToTarget(llGetPos(), .1)
default {
    moving_start(){ 
        vector ac;
        // Go forever         
        while(llVecMag(ac = llGetAccel()) > .001) { //We're accelerating...
            llApplyImpulse(-ac, 0); //Slow us down.
        }
    }
}
```

## See Also
### Functions
* [[llGetOmega]]
   * [[llGetVel]]
   * [[llGetTorque]]
   * [[llGetMass]]
   * [[llGetForce]]
   * [[llSetForce]]
   * [[llSetTorque]]
   * [[llSetForceAndTorque]]
