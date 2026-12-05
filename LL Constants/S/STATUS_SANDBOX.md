# [Constant](constants): [[integer]] STATUS_SANDBOX = 0x20;
Status flag (default [[FALSE]]) that restricts the object's physical movement to within its creation region and a short distance (10 to 20 meters) from its creation point to prevent it from escaping.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x20` (32) |
| Used with | [[llGetStatus]], [[llSetStatus]] |

## Examples
### Example 1
A demonstration script. The object containing this script will be stopped from reaching the programed destination. The physics will be removed and the script will error (needing to be reset).

```LSL
default
{
    state_entry()
    {
        llSetStatus(STATUS_PHYSICS | STATUS_SANDBOX, TRUE); // Switch physical and sandbox on.
        llMoveToTarget(llGetPos() + <0.0, 0.0, 20.0>, 1.0); // Attempt to move to a point outside the "sandbox".
    }
}
// After being stopped, physics can only be enabled again when the object is moved back to within the "sandbox".
// If the script is reset (manually or by a call to llResetOtherScript from another script in the same prim)...
// ...the sandbox center will be reset to the objects position at that time.

// Very handy when developing physical objects that may not behave as expected.
```

## See Also
### Functions
* [[llSetStatus]]
* [[llGetStatus]]
