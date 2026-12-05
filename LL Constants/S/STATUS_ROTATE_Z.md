# [Constant](constants): [[integer]] STATUS_ROTATE_Z = 0x8;
Status flag (default [[TRUE]]) that allows physical rotation on the object's local Z-axis. Setting to [[FALSE]] prevents physical rotation around the local Z-axis.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x8` (8) |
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
