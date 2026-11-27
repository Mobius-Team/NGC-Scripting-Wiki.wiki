# [Function](functions): [[integer]] osListAsInteger( [[list]] src, [[integer]] index );
# [Function](functions): [[float]] osListAsFloat( [[list]] src, [[integer]] index );
# [Function](functions): [[string]] osListAsString( [[list]] src, [[integer]] index );
# [Function](functions): [[vector]] osListAsVector( [[list]] src, [[integer]] index );
# [Function](functions): [[rotation]] osListAsRotation( [[list]] src, [[integer]] index );
Return the element at index as integer, float, string, vector or rotation. Index must me >= 0 and the element on at that position must be of the requested type. Because of this restrictions, This should be a bit faster than the llList2* functions

|  |  |
| :---: | :---- |
| Threat Level | This function does not do a threat level check |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL

```

## Notes
add to 0.9.3.1

---
