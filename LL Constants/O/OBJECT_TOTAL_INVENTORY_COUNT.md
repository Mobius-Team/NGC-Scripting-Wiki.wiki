# [Constant](constants): [[integer]] OBJECT_TOTAL_INVENTORY_COUNT = 31;
Flag used with [[llGetObjectDetails]] to get the total number of inventory items inside the object. Requires the script and target object to share the same owner.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `31` |
| Used with | [[llGetObjectDetails]] |

## Caveats
* Only returns the total number of inventory items for the entire linkset, regardless of whether the UUID belongs to a root or a link.

## See Also
### Functions
* [[llGetObjectDetails]]
