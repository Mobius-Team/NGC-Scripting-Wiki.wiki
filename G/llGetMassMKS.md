# [Function](functions): [[float]] llGetMassMKS();
Returns a float representing the mass of the object in kilograms. Functionally identical to [[llGetMass]] except for using MKS (metric) units.

**MKS** as used in the name of this function is likely a reference to the [MKS system of units](https://en.wikipedia.org/wiki/MKS_system_of_units) (Meter, Kilogram, Second), which form the base of SI units (with some minor differences).

## Caveats
* Attachments do not effect an avatar's mass, only certain Appearance settings.
   * Avatar mass is reported to either be unexpectedly low (when measured using [[llGetMass]]) or unexpectedly high (when measured using [[llGetMassMKS]]). This is likely due to the weight being calculated based on a fixed value, with a modifier for height. The fixed value being used is incorrect, likely due to an incorrect density value being used.

## Examples
### Example 1
```LSL
//Reports an object's mass in Lindograms and Kilograms.
default
{
    touch_start()
    {
        llSay(0,"My weight in Lindograms: " + (string)llGetMass() + "\nMy weight in Kilograms: " + (string)llGetMassMKS());
    }
}
```

## Notes
* the Kilogram value seems to be the Lindogram value multiplied by 100.

## See Also
### Functions
* [[llGetObjectMass]] – Gets the object mass (in Lindograms)
   * [[llGetForce]] – Gets the objects force
   * [[llGetOmega]]
   * [[llGetVel]]
   * [[llGetTorque]]
   * [[llGetAccel]]
   * [[llGetMass]] – Get the mass of an object (in Lindograms)
