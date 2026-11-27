# [Function](functions): osKickAvatar( [[string]] FirstName, [[string]] SurName, [[string]] alert );
# [Function](functions): osKickAvatar( [[key]] agentId, [[string]] alert );
Kicks the selected avatar, closing its connection.

Agent key argument version added February 20, 2019

|  |  |
| :---: | :---- |
| Threat Level | Severe |
| Permissions | `${OSSL\|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osKickAvatar Script Example
//
 
default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osKickAvatar usage.");
    }
 
    touch_start(integer number) 
    {
        osKickAvatar("AvatarFirst", "AvatarLast", "You have been kicked!");
    }
}
```

---
