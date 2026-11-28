# [Function](functions): [[vector]] llGetScale();
Returns a vector representing the physical scale (dimensions in meters) of the prim containing the script.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer total_number)
    {
        llSay(0, "My dimensions are: " + (string)llGetScale());
    }
}
```

## See Also
### Functions
* [[llSetScale]] – Sets the prims size
   * [[llSetPrimitiveParams]] – Sets prims attributes
   * [[llGetPrimitiveParams]] – Gets prims attributes
