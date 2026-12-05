# [Constant](constants): [[integer]] PERMISSION_CONTROL_CAMERA = 0x00800;
Runtime permission that allows the script to control the agent's camera. The agent must be sitting on or attached to the object, and permission is automatically revoked on standing up or detaching.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x00800` (2048) |
| Used with | [[llRequestPermissions]], [[run_time_permissions]] |

## Caveats
* This permission can only be granted if the avatar is sitting on or wearing the object containing the script.

## See Also
### Functions
* [[llSetCameraParams]]
* [[llClearCameraParams]]
* [[llGetPermissions]] – Get the permissions granted
* [[llRequestPermissions]] – Request permissions
### Events
* [[run_time_permissions]] – Permission receiving event
