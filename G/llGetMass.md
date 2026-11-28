# [Function](functions): [[float]] llGetMass();
Returns a float representing the mass of the object (in lindograms). Returns the total linkset mass if called from the root, or the individual prim's mass if called from a child prim. Returns the wearer's mass if inside an attachment.

## Caveats
* The mass reported by this function is in [lindograms](https://wiki.secondlife.com/wiki/#Lindograms), which function the same as kilograms within the bounds of Second Life, but not elsewhere. ([See below](https://wiki.secondlife.com/wiki/#Lindograms))
* Attachments do not affect an avatar's mass, only certain Appearance settings.
   * Avatar mass is reported to either be unexpectedly low (when measured using [[llGetMass]]) or unexpectedly high (when measured using [[llGetMassMKS]]). This is likely due to the weight being calculated based on a fixed value, with a modifier for height. The fixed value being used is incorrect, likely due to an incorrect density value being used.

## Examples
### Example 1
```LSL
//A way of making a constant force that returns the same speed visually whatever the object is
default
{
    touch_start()
    {
        llApplyImpulse(<0.0, 0.0, 5.0> * llGetMass(), FALSE);
        // This fires the object up at the same m/s whatever the size (or difference!)
    }
}//Written by El Taka
```

## See Also
### Functions
* [[llGetObjectMass]] – Gets the object mass (in lindograms)
   * [[llGetForce]] – Gets the objects force
   * [[llGetOmega]]
   * [[llGetVel]]
   * [[llGetTorque]]
   * [[llGetAccel]]
   * [[llGetMassMKS]] – Get the mass of an object (in kilograms)
