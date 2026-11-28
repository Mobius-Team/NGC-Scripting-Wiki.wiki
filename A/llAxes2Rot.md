# [Function](functions): [[rotation]] llAxes2Rot( [[vector]] fwd, [[vector]] left, [[vector]] up );
Returns the rotation defined by the coordinate axes fwd, left, and up.

   * [[vector]] **fwd** – Forward/back directional vector of the rotation.
   * [[vector]] **left** – Left/right directional vector of the rotation.
   * [[vector]] **up** – Up/down directional vector of the rotation.

All three vectors must be mutually orthogonal unit vectors.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        vector i = < 1.0, 0.0, 0.0>;
        vector j = < 0.0, 1.0, 0.0>;
        vector k = < 0.0, 0.0, 1.0>;

        rotation rot = llAxes2Rot( j, -i, k );

        llSay(0, (string) (llRot2Euler(rot) * RAD_TO_DEG) );
    }
}
```
This script displays:
   Object: <-0.00000, 0.00000, 90.00000>
which shows that (**j**, **-i**, **k**) is obtained by rotating (**i**, **j**, **k**) 90 degrees around z direction.

## Notes
Technically, only the first two vectors are needed to define this rotation, which can be done by calling any of these:

```LSL
llAxes2Rot(fwd, left, fwd % left);
llAxes2Rot(left % up, left, up);
llAxes2Rot(fwd, up % fwd, up);
```
