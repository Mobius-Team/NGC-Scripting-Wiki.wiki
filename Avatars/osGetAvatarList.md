# [Function](functions): [[list]] osGetAvatarList();
Returns a strided list of the UUID, position, and name of each avatar in the region except the owner.

This function is similar to [[osGetAgents]] but returns enough info for a radar.

|  |  |
| :---: | :---- |
| Threat Level | None |
| Permissions | `${OSSL\|osslParcelOG}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |
| C# Syntax | `LSL_List osGetAvatarList()` |

## Examples
### Example 1
```LSL
//
// osGetAvatarList Script Example
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osGetAvatarList usage.");
    }

    touch_start(integer number) 
    {
        list avatars = osGetAvatarList();

        if (avatars == [])
        {
            llSay(PUBLIC_CHANNEL, "You must be the owner. There is nobody else here who could have touched me.");
        }
            
        else
        {
            llSay(PUBLIC_CHANNEL, "Avatars in this sim (without the owner): " + llList2CSV(avatars));
        }
    }
}
```

## Notes
This function was added in 0.7

## See Also
### Functions
   * [[osGetAgents]]

---
