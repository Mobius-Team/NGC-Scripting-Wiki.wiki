# [Constant](constants): [[integer]] OBJECT_OMEGA = 29;
Flag used with [[llGetObjectDetails]] to get the rotational (angular) velocity of an object in radians per second.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `29` |
| Used with | [[llGetObjectDetails]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llTargetOmega(<0,0,0.5>, 1, 1);
    }

    touch_start(integer total_number)
    {
        llSay(0, (string)llGetObjectDetails(llGetKey(), [OBJECT_OMEGA]));
    }
}
```

## See Also
### Functions
* [[llGetObjectDetails]]
* [[llGetOmega]]
* [[llGetAccel]]
* [[llGetVel]]
* [[llGetForce]] – Gets the objects force
* [[llGetTorque]]
* [[llGetMass]]
* [[llTargetOmega]] – Rotates the object around axis
