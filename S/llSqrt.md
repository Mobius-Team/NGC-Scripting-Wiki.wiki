# [Function](functions): [[float]] llSqrt( [[float]] val );
Returns the square root of val. If negative, return NaN.

   * [[float]] **val** – Positive float value (must be >= 0.0).

For imaginary results (val < 0.0), a Math Error is triggered under LSO , or 'NaN' (Not A Number)  is returned under Mono

## Caveats
* Crashes the script if passed a negative number.

## Examples
### Example 1
```LSL
default
{
  state_entry()
  {
    float num1 = llFrand(100.0);

    llOwnerSay("The square root of " + (string)num1 + " is " + (string)llSqrt(num1));
  }
}
```

## Notes
* If you need the square root of two, you can use the constant [SQRT2](https://wiki.secondlife.com/wiki/SQRT2).
* Other roots can be computed by [[llPow]](**val**, 1.0/**root**).

## See Also
### Functions
* [[llLog]]
   * [[llLog10]]
   * [[llPow]]
