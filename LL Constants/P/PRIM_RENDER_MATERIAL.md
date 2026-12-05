# [Constant](constants): [[integer]] PRIM_RENDER_MATERIAL = 49;
Prim parameter [PRIM_RENDER_MATERIAL, integer face, string material] to get or set face material settings. Note: Setting this clears most PRIM_GLTF_* properties on the face, except for repeats, offsets, and rotation_in_radians.

`[ PRIM_RENDER_MATERIAL, integer face, asset render_material ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `49` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
* [[llSetRenderMaterial]]
* [[llSetLinkRenderMaterial]]
### Events
* [[changed]]
### Constants
* [[CHANGED_RENDER_MATERIAL]]
