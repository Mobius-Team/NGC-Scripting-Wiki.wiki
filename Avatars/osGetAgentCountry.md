# [Function](functions): [[string]] osGetAgentCountry( [[key]] avatarID );
Returns a string that indicates the country in which an avatar is located.

### See Also

* [[osGetAgentIP]]
* [[osGetAgentCountry]]
* [[osDetectedCountry]]

|  |  |
| :---: | :---- |
| Threat Level | None |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
 
//
// Sample script using osGetAgentCountry
// 

default
{
   state_entry()
   {
       llSay(0, "Script running");
   }

   touch_end(integer num)
   {
       key avatar_id = llDetectedKey(0);
       string country = osGetAgentCountry(avatar_id);
       llSay(0, "Avatar with id " +(string)avatar_id + " is in country " + country);
   }
}
```

## Notes
Added November 11, 2018 in 0.9.1.0 (commit #7bcef500).

The country information must be added to grid database using external user admin tools

## See Also
### Functions
   * [[osGetAgentIP]]
   * [[osDetectedCountry]]

---
