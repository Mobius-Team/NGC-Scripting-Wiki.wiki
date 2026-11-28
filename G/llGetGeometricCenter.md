# [Function](functions): [[vector]] llGetGeometricCenter();
Returns a vector representing the geometric center of the object relative to its root prim.

## Caveats
The "geometric center" is different from the "center" in viewer's build tools and also different from what [[llRezObject]] considers to be the "center" of a linkset.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        llOwnerSay("Geometric center of the object relative to the root prim: " + (string)llGetGeometricCenter());
    }
}
```

## Notes
* The "geometric center" is the average of all linked prim centers. Mathematically, it's the root-relative positions of all linked prims in the linkset added together and divided by the number of prims in the linkset.

## See Also
### Functions
* [[llGetCenterOfMass]]
