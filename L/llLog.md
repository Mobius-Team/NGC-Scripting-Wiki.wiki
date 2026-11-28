# [Function](functions): [[float]] llLog( [[float]] val );
Returns natural (base e) logarithm of val. If negative, return 0.0.

   * [[float]] **val** – Number to compute the logarithm of.

To get the base 10 logarithm use llLog10.

## Examples
### Example 1
```LSL
default
{
  state_entry()
  {
    float num1 = llFrand(100.0);

    llOwnerSay("The natural logarithm of " + (string)num1 + " is " + (string)llLog(num1));
  }
}
```
### Example 2
```LSL
float findexp(float result, float base)
{
    return llLog(result)/llLog(base);
}
default
{
    touch_start(integer total_number)
    {
        llSay(0, (string)findexp(8.0,2.0));
        //returns 3.0
    }
}
```

## Notes
There are only two log functions [[llLog]] and [[llLog10]]. Errors introduced as a result of floating-point arithmetic are most noticable when working with logarithms. [[llLog]] should be used instead of [[llLog10]] when converting the base of the logarithm.

```LSL
float LogBaseN = llLog(value) / llLog(Base); //This technique introduces errors but is the only way
```

If Base is a constant, your script will run faster if you calculate it's log and divide by that constant instead.

| Number | logarithm |
| :--- | :--- |
| \| 2 |   |
| \| 4 |   |
| \| 8 |   |
| \| 10 |   |
| \| 16 |   |
| \| 32 |   |
| \| 64 |   |
| \| 128 |   |
| \| 256 |   |

## See Also
### Functions
* [[llLog10]]
   * [[llPow]]
   * [[llSqrt]]
### Articles
* [Natural logarithm](https://en.wikipedia.org/wiki/Natural_logarithm)
