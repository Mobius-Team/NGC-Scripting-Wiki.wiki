# [Constant](constants): [[integer]] STATUS_BLOCK_GRAB = 0x40;
Status flag (default [[FALSE]]) that blocks click-and-drag grab movements on unlinked prims or the root prim of a linkset. Useful for preventing physical objects from being trivially disturbed.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x40` (64) |
| Used with | [[llGetStatus]], [[llSetStatus]] |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // Block grabbing in this prim or the root if in a link_set
        llSetStatus(STATUS_BLOCK_GRAB, TRUE);
    }
}
```

## See Also
### Functions
* [[llDetectedGrab]] – not really -->
* [[llSetStatus]]
* [[llGetStatus]]
### Events
* Touch
