# [Function](functions): osCauseHealing( [[key]] avatar, [[float]] healing );
This does the opposite of osCauseDamage. It gives health to the avatar.

### See Also

* [[osGetHealth]]
* [[osSetHealth]]
* [[osGetHealRate]]
* [[osSetHealRate]]
* [[osCauseDamage]]
* [[osCauseHealing]]

|  |  |
| :---: | :---- |
| Threat Level | High |
| Permissions | `${OSSL\|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osCauseHealing Script Example
//

default
{
    state_entry()
    {
        // Cause healing to the owner of the object where the script is located
        // The second parameter '50' specifies the amount of healing, in this case, 50 points
        osCauseHealing(llGetOwner(), 50);
    }
}
```

## Notes
Implemented December 30,2009 by Revolution in GIT# 87959464c9db8948bed89909913400bc2eb7524d - Rev 11850

## See Also
### Functions
   * [[osGetHealth]]
   * [[osSetHealth]]
   * [[osGetHealRate]]
   * [[osSetHealRate]]
   * [[osCauseDamage]]

---
