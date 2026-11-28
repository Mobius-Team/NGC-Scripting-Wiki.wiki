# [Function](functions): [[float]] llAsin( [[float]] val );
Returns the arcsine of val in radians.

   * [[float]] **val** – A number in the range [-1.0, 1.0].

The returned value is in the range [-[PI_BY_TWO](https://wiki.secondlife.com/wiki/PI_BY_TWO), PI_BY_TWO], or  signifying a complex result when the parameter is out of range.

## Caveats
* Triggers a Math Error for complex results if not compiled in Mono.

## Examples
### Example 1
```LSL
// Touch the object with this script in it to see the arcsine of random numbers!
default
{
    touch_start(integer num)
    {
        float r = llFrand(2) - 1.0;
        llOwnerSay("The arcsine of " + (string)r + " is " + (string)llAsin(r));
    }
}
```

## See Also
### Functions
* [[llSin]]  – sine
   * [[llCos]] [[llAcos]] – cosine & inverse cosine
   * [[llTan]] [[llAtan2]] – tangent & inverse tangent
### Articles
* [Inverse trigonometric function](https://en.wikipedia.org/wiki/Inverse_trigonometric_function)
