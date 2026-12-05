# [Constant](constants): [[integer]] OBJECT_LAST_OWNER_ID = 27;
Flag used with [[llGetObjectDetails]] to get the key of the previous owner. For group-owned objects, returns the avatar who deeded it. Returns [[NULL_KEY]] for avatars, untransferred objects, or objects taken to inventory and re-rezzed.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `27` |
| Used with | [[llGetObjectDetails]] |

## See Also
### Functions
* [[llGetObjectDetails]]
