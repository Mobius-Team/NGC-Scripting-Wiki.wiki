# [Constant](constants): [[integer]] PARCEL_COUNT_GROUP = 2;
Used with [[llGetParcelPrimCount]] to get the total land impact of objects not owned by the parcel owner but set to or owned by the parcel's group.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `2` |
| Used with | [[llGetParcelPrimCount]] |

## Caveats
* Does not count prims owned by the parcel owner that are also shared with the group.

## See Also
### Functions
* [[llGetParcelPrimCount]]
* [[llGetParcelMaxPrims]]
