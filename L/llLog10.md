# [Function](functions): [[float]] llLog10( [[float]] val );
Returns base-10 (common) logarithm of val. If negative, return 0.0.

   * [[float]] **val** – Number to compute the logarithm of.

To get the [natural logarithm](https://en.wikipedia.org/wiki/natural_logarithm) use [[llLog]].

llLog10 should only be used where the base 10 log is needed, all other applications should use [[llLog]] instead.

## Examples
### Example 1
```LSL
default
{
  state_entry()
  {
    float num1 = llFrand(100.0);

    llOwnerSay("The base 10 logarithm of " + (string)num1 + " is " + (string)llLog10(num1));
  }
}
```

## Notes
There are only two log functions [[llLog]] and [[llLog10]]. Errors introduced as a result of floating-point arithmetic are most noticable when working with logarithms. [[llLog]] should be used instead of [[llLog10]] when converting the base of the logarithm.

```LSL
float LogBaseN = llLog(value) / llLog(Base); //This technique introduces errors but is the only way
```

## See Also
### Functions
* [[llLog]]
   * [[llPow]]
   * [[llSqrt]]
### Articles
* [Logarithm](https://en.wikipedia.org/wiki/Logarithm)
