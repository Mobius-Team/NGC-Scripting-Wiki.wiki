# [Constant](constants): [[integer]] STATUS_DIE_AT_EDGE = 0x80;
Status flag (default [[TRUE]]) that causes the object to be deleted (and not returned) if it goes off-world (useful for bullets or rockets). Overridden by [[STATUS_RETURN_AT_EDGE]].

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x80` (128) |
| Used with | [[llGetStatus]], [[llSetStatus]] |

## See Also
### Functions
* [[llSetStatus]]
* [[llGetStatus]]
* [[llEdgeOfWorld]]
