# [Constant](constants): [[integer]] STATUS_PHYSICS = 0x1;
Status flag (default [[FALSE]]) that controls whether the object responds to physical interactions, gravity, and forces.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x1` (1) |
| Used with | [[llGetStatus]], [[llSetStatus]] |

## Examples
### Example 1
Simple script to turn on and off the physics of an object.

```LSL
default
{
    state_entry()
    {
        llSetTimerEvent(llFrand(10) + 5.0); // Set a random time in seconds between 5 and 15
    }
    timer()
    {
        if(!llGetStatus(STATUS_PHYSICS)) // Check the physical status is non-phys
        {
            llSetStatus(STATUS_PHYSICS, TRUE); // Set the object physical
            llMoveToTarget(llGetPos() + <0.0,0.0,10.0>, 1.0); // Move to a point 10 meters above the present position
        }
        else // If physical
        {
            llSetStatus(STATUS_PHYSICS, FALSE); // Set the object non-phys
            llSetTimerEvent(0.0); // Stop the timer
        }
    }
}
```

## See Also
### Functions
* [[llSetStatus]]
* [[llGetStatus]]
