# [Function](functions): [[integer]] llCeil( [[float]] val );
Returns val rounded toward positive infinity. In other words, returns the smallest integer greater than or equal to val.

   * [[float]] **val** – Number to round up.

## Caveats
* The returned value is -2147483648 (0x80000000) if the arithmetic result is outside of the range of valid integers (-2147483648 to 2147483647)

## Examples
### Example 1
```LSL
default
{
   state_entry()
   {
       llSay(0, "The ceil value of -4.5 is: " + (string)llCeil(-4.5));
//              "The ceil value of -4.5 is: -4"

       llSay(0, "The ceil value of -4.9 is: " + (string)llCeil(-4.9));
//              "The ceil value of -4.9 is: -4"

       llSay(0, "The ceil value of -4.1 is: " + (string)llCeil(-4.1));
//              "The ceil value of -4.1 is: -4"

       llSay(0, "The ceil value of 4.5 is: " + (string)llCeil(4.5));
//              "The ceil value of 4.5 is: 5"

       llSay(0, "The ceil value of 4.9 is: " + (string)llCeil(4.9));
//              "The ceil value of 4.9 is: 5"

       llSay(0, "The ceil value of 4.1 is: " + (string)llCeil(4.1));
//              "The ceil value of 4.1 is: 5"
    }
}
```

## See Also
### Functions
* [[llRound]] – Rounds the float to an integer towards the closest integer
   * [[llFloor]] – Rounds the float to an integer towards negative infinity
