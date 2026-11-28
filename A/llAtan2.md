# [Function](functions): [[float]] llAtan2( [[float]] y, [[float]] x );
Returns the arctangent of y/x in radians, using the signs to determine the quadrant. Note the argument order: Y is the first parameter, X is the second parameter.

   * [[float]] **y** – Y coordinate.
   * [[float]] **x** – X coordinate.

If **x** is positive zero and...
* **y** is zero, **zero** is returned.
* **y** is positive, **PI/2** is returned.
* **y** is negative, **-PI/2** is returned.

If **x** is negative zero and...
* **y** is positive zero, **PI** is returned.
* **y** is negative zero, **-PI** is returned.
* **y** is positive, **PI/2** is returned.
* **y** is negative, **-PI/2** is returned.

Or

```LSL
if((string)x != (string)0.0 && y == 0.0)//negative zero
    return PI * ~-2*((string)y != (string)0.0));
return ((y > 0) - (y < 0)) * PI_BY_TWO;
```

The returned value is in the range [-[PI](https://wiki.secondlife.com/wiki/PI), PI].

Similar to the [arctangent](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions)(**y**/**x**) except it utilizes the signs of **x** & **y** to determine the quadrant and avoids  division by zero.

## Examples
### Example 1
```LSL
default
{
  state_entry()
  {
    float num1 = llFrand(100.0);
    float num2 = llFrand(100.0);

    llOwnerSay("y = " + (string)num1);
    llOwnerSay("x = " + (string)num2);

    llOwnerSay("The arctangent of y divided by x is " + (string)llAtan2(num1, num2));
  }
}
```
### Example 2
```LSL
//Function with input of a vector determining the position of a target and returning
//a string with the literal compass-direction of that target towards your position
//by Ramana Sweetwater 2009/01, any use allowed license :-)
//corrected by Patrick Muggins

string compass (vector target) 
{
    vector source = llGetPos();
    list DIRS =["W","NW","N","NE","E","SE","S","SW","W"];
    integer index = llCeil(3.5 - (4 * llAtan2(target.y - source.y, target.x - source.x) / PI));
    return llList2String(DIRS, index);
}
```
[/Compass QA](https://wiki.secondlife.com/wiki//Compass_QA)

## See Also
### Functions
* [[llSin]] [[llAsin]] – sine & inverse Sine
   * [[llCos]] [[llAcos]] – cosine & inverse cosine
   * [[llTan]]  – tangent
### Articles
* [Atan2](https://en.wikipedia.org/wiki/Atan2)
   * [Inverse trigonometric function](https://en.wikipedia.org/wiki/Inverse_trigonometric_function)
