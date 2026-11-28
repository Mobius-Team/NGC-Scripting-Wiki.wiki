# [Function](functions): [[vector]] llVecNorm( [[vector]] vec );
Returns the normalized unit vector pointing the same direction as vec. If \<0, 0, 0>, return \<0, 0, 0>.

   * [[vector]] **vec** – Vector to normalize.

If **vec** is a [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR), than the value returned is a [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR).

## Examples
### Example 1
```LSL
default {
    state_entry()
    {
        vector input = <1.0,2.0,3.0>;
        llSay(0,"The unit vector on "+(string)input+" is: "+(string)llVecNorm(input) );
    }
}
```

## Notes
* Mathematically equivalent to:
   * vec / [[llVecMag]]( vec )
   * vec / llSqrt( vec.x * vec.x + vec.y * vec.y + vec.z * vec.z )

## See Also
### Functions
* [[llVecMag]]
   * [[llVecDist]]
