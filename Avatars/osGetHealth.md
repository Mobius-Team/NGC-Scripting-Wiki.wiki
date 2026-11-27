# [Function](functions): [[float]] osGetHealth( [[key]] avatar );
Gets an avatars health by key and returns the value as a float.

### See Also

* [[osGetHealth]]
* [[osSetHealth]]
* [[osGetHealRate]]
* [[osSetHealRate]]
* [[osCauseDamage]]
* [[osCauseHealing]]

|  |  |
| :---: | :---- |
| Threat Level | None |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osGetHealth Script Example
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osGetHealth usage.");
    }

    touch(integer number)
    {
        key agentID = llDetectedKey(0);
        osCauseDamage(agentID, 50.0);
        llSay(PUBLIC_CHANNEL, llKey2Name(agentID) + " has " + (string)osGetHealth(agentID) + "% health left.");
    }
}
```

## Notes
This function was added in 0.7.5-post-fixes

## See Also
### Functions
   * [[osSetHealth]]
   * [[osGetHealRate]]
   * [[osSetHealRate]]
   * [[osCauseDamage]]
   * [[osCauseHealing]]

---
