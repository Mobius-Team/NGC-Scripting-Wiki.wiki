# [Function](functions): osClearInertia();
clears the effect of osSetInertia* functions. Link set total mass, center of mass and inertia will be the values estimated by default from the link set parts.

**Caution !** Only supported by **ubOde** for now

### See Also

* [[osSetInertia]]
* [[osSetInertiaAsBox]]
* [[osSetInertiaAsSphere]]
* [[osSetInertiaAsCylinder]]

|  |  |
| :---: | :---- |
| Threat Level | This function does not do a threat level check |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
// Example of osClearInertia

default
{
    state_entry()
    {
        ...
        osClearInertia();
        ...
    }
}
```

## Notes
This function was added in 0.9.0.1

## See Also
### Functions
   * [[osSetInertia]]
   * [[osSetInertiaAsBox]]
   * [[osSetInertiaAsSphere]]
   * [[osSetInertiaAsCylinder]]

---
