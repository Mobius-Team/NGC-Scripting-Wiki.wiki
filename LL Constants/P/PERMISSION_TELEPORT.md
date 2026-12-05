# [Constant](constants): [[integer]] PERMISSION_TELEPORT = 0x01000;
Runtime permission required to teleport the agent using the [[llTeleportAgent]] function.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x01000` (4096) |
| Used with | [[llRequestPermissions]], [[run_time_permissions]] |

## Caveats
* Cannot be granted by [[temporary attachments|llAttachToAvatarTemp]]. If attempted, the following error will be returned: *"Temporary attachments cannot request runtime permissions to teleport"*

## See Also
### Functions
* [[llTeleportAgent]]
### Events
* [[run_time_permissions]] – Permission receiving event
