# [Function](functions): [[string]] osWindActiveModelPluginName();
Gets active wind plugin name, specified by "wind_plugin" in OpenSim.ini ("SimpleRandomWind" or "ConfigurableWind").

### See Also

* [[osGetWindParam]]
* [[osSetWindParam]]

|  |  |
| :---: | :---- |
| Threat Level | None |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osWindActiveModelPluginName Script Example
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osWindActiveModelPluginName usage.");
    }

    touch_start(integer number)
    {
        llSay(PUBLIC_CHANNEL, "The wind active model plugin name is \"" + osWindActiveModelPluginName() + "\".");         
    }
}
```

## See Also
### Functions
   * [[osGetWindParam]]
   * [[osSetWindParam]]

---
