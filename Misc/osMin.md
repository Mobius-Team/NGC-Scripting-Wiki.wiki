# [Function](functions): [[float]] osMin( [[float]] a, [[float]] b );
Returns the smaller of two numbers. Wraps to the system Math.Min() function.

### See Also

* [[osMin]]
* [[osMax]]

|  |  |
| :---: | :---- |
| Threat Level | This function does not do a threat level check |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osMin Script Exemple
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osMin usage.");
    }
 
    touch_start(integer number)
    {
        float a = llFrand(10.0);
        float b = llFrand(10.0);
        llSay(PUBLIC_CHANNEL, "\nThe smaller value between " + (string)a + " and " + (string)b + " is " + (string)osMin(a, b));
    }
}
```

## Notes
This function was added in 0.7.4-post-fixes

## See Also
### Functions
   * [[osMax]]

---
