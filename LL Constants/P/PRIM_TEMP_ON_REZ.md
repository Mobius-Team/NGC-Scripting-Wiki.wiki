# [Constant](constants): [[integer]] PRIM_TEMP_ON_REZ = 4;
Prim parameter used to get or set the object's temporary status. Temporary objects live until the next garbage collection cycle (about 1 minute), do not count against normal prim limits, but are subject to regional limits.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `4` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Caveats
* The maximum temporary prims allowed are based on the regular prim limit: 

`(regular_prim_limit - current_regular_prims) + minimum(0.5 * regular_prim_limit + 400, 1000)` 

See this [forum post](http://forums.secondlife.com/showthread.php?t=305651) and SVC-2380 for details.
* The garbage collection timer is cumulative and cannot be reset.  You can turn TEMP_ON_REZ off which stops the timer running but it will continue from where it left off if TEMP_ON_REZ is restored.
* Meshes are different than ordinary Prims and Sculpts when set Temporary. 

They still count against the Parcel and Sim Prim Limits. See: http://wiki.secondlife.com/wiki/Mesh_Prim_Equivalence_test#Temporary_meshes

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
* [[llRezObject]]
### Events
* [[changed]]
