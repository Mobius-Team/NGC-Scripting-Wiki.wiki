# [Function](functions): [[float]] llPow( [[float]] base, [[float]] exponent );
Returns base raised to the power exponent. If result is imaginary, returns NaN.

   * [[float]] **base** – Base number.
   * [[float]] **exponent** – Exponent number.

Returns  when **base** is negative and **exponent** is not an integer (an imaginary result, `(**exponent** != ([[integer]])**exponent**) && (**base** < 0.0)`).

## Caveats
* If **exponent** is a static integer and not a variable, llPow is dramatically slower than simple repeated multiplication, i.e. it's much faster to do `val = base*base*base` instead of `val = llPow(base, 3)`.
* Triggers a Math Error for imaginary results if not compiled in Mono.

## Examples
### Example 1
```LSL
default {
     state_entry() {
          llOwnerSay("llPow(5, .5) (" + (string)llPow(5, .5) + ") is equal to llSqrt(5) (" 
                      + (string)llSqrt(5) + ").");
     }
}
```

## See Also
### Functions
* [[llLog]]
   * [[llLog10]]
   * [[llSqrt]]
