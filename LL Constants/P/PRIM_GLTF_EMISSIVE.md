# [Constant](constants): [[integer]] PRIM_GLTF_EMISSIVE = 46;
Prim parameter to get or set the GLTF emission override of a face. Requires face, texture, repeats, offsets, rotation, and emissive_tint (specified in linear space; use llsRGB2Linear).

`[ PRIM_GLTF_EMISSIVE, integer face, asset texture, vector repeats, vector offsets, float rotation_in_radians, vector emissive_tint ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `46` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
