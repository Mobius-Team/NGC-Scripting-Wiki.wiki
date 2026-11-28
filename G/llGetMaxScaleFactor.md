# [Function](functions): [[float]] llGetMaxScaleFactor();
Returns a float representing the maximum scale factor that can be applied to the object via [[llScaleByFactor]] without violating size or linkability limits.

## Examples
### Example 1
```LSL
default
{ 
    touch_start(integer total_number)
    {
        float min_factor = llGetMinScaleFactor();
        float max_factor = llGetMaxScaleFactor();
        llSay(0, "Choose a value between " + (string)min_factor + " and " + (string)max_factor
            + " when calling llScaleByFactor() on this linkset.");
    }
}
```

## See Also
### Functions
* [[llScaleByFactor]]
   * [[llGetMaxScaleFactor]]
   * [[llGetMinScaleFactor]]
