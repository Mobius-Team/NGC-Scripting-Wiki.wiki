# [Constant](constants): [[integer]] PARCEL_COUNT_TEMP = 5;
Used with [[llGetParcelPrimCount]] to get the total land impact of temporary (temp-on-rez) objects.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `5` |
| Used with | [[llGetParcelPrimCount]] |

## Caveats
* Meshes are different than ordinary Prims and Sculpts when set Temporary. 

They still count against the Parcel and Sim Prim Limits. See: [Mesh_Prim_Equivalence_test#Temporary_meshes](https://wiki.secondlife.com/wiki/Mesh_Prim_Equivalence_test#Temporary_meshes)

## See Also
### Functions
* [[llGetParcelPrimCount]]
* [[llGetParcelMaxPrims]]
