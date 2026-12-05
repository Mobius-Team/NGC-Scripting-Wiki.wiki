# [Constant](constants): [[integer]] STATUS_ROTATE_X = 0x2;
Status flag (default [[TRUE]]) that allows physical rotation on the object's local X-axis. Setting to [[FALSE]] prevents physical rotation around the local X-axis. For example, a sit-and-spin device spins around the Z axis (up) but not around the X or Y axes.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x2` (2) |
| Used with | [[llGetStatus]], [[llSetStatus]] |

## Examples
### Example 1
A simple demonstration of the use of the STATUS_ROTATE_* constants.

```LSL
default
{
    state_entry()
    {
        llSetPrimitiveParams([PRIM_TYPE, PRIM_TYPE_SPHERE, 0, <0.0, 1.0, 0.0>, 0.0, <0.0, 0.0, 0.0>, <0.0, 1.0, 0.0>,
                              PRIM_SIZE, <1.0, 1.0, 1.0>]); // Create a ball
        llSetStatus(STATUS_ROTATE_X | STATUS_ROTATE_Y | STATUS_ROTATE_Z, FALSE); // Set a block on all physical rotation.
        llSetStatus(STATUS_PHYSICS, TRUE); // Set physical.
        
        // Congratulations! You have created a ball that won't roll.
    }
}
```

## See Also
### Functions
* [[llSetStatus]]
* [[llGetStatus]]
