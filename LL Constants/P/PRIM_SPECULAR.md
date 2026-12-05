# [Constant](constants): [[integer]] PRIM_SPECULAR = 36;
Prim parameter to get or set the Blinn-Phong specular map texture settings of a face. Requires face, texture, repeats, offsets, rotation_in_radians, color, glossy, and environment arguments.

`[ PRIM_SPECULAR, integer face, asset texture, vector repeats, vector offsets, float rotation_in_radians, vector color, integer glossiness, integer environment ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `36` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
