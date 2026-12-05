# [Constant](constants): [[integer]] STATUS_BLOCK_GRAB_OBJECT = 0x400;
Status flag that blocks click-and-drag grab movements on all prims across the entire linkset.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x400` (1024) |
| Used with | [[llGetStatus]], [[llSetStatus]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // Block grabbing of every prim in an object
        llSetStatus(STATUS_BLOCK_GRAB_OBJECT, TRUE);
    }
}
```

## See Also
### Functions
* [[llDetectedGrab]] – -->
* [[llSetStatus]]
* [[llGetStatus]]
### Events
* Touch
