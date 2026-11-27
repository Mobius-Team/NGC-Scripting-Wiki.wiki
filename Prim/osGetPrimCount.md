# [Function](functions): [[integer]] osGetPrimCount();
# [Function](functions): [[integer]] osGetPrimCount( [[key]] objectID );
returns the number of prims of the current linkset or of the linkset that includes a prim with UUID objectID.

Unlike ll* versions, does not count sitting avatars and does work on attachments.

|  |  |
| :---: | :---- |
| Threat Level | This function does not do a threat level check |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
       llSay(0, "Script running");
    }
    touch_start(integer num)
    {
        llOwnerSay(" this linkset has " + (string) osGetPrimCount() + " prims");
    }
}
```

## Notes
This function was added in 0.9.3.0

---
