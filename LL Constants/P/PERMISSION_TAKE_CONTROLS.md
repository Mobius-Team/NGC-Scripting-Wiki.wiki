# [Constant](constants): [[integer]] PERMISSION_TAKE_CONTROLS = 0x00004;
Runtime permission that allows the script to successfully call the [[llTakeControls]] function to intercept the agent's controls.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x00004` (4) |
| Used with | [[llRequestPermissions]], [[run_time_permissions]] |

## See Also
### Functions
* [[llTakeControls]]
* [[llReleaseControls]] – Cancels any active llTakeControls *and* releases PERMISSION_TAKE_CONTROLS
* [[llGetPermissions]] – Get the permissions granted
* [[llRequestPermissions]] – Request permissions
### Events
* [[run_time_permissions]] – Permission receiving event
