# [Constant](constants): [[integer]] PRIM_PROJECTOR = 42;
Prim parameter [PRIM_PROJECTOR, string texture, float fov, float focus, float ambiance] to configure light projection settings. If the prim is not configured as a projector, the texture key will return [[NULL_KEY]].

`[ PRIM_PROJECTOR, string texture, float fov, float focus, float ambiance ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `42` |
| Used with | [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
