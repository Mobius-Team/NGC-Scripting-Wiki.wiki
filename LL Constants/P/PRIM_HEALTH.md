# [Constant](constants): [[integer]] PRIM_HEALTH = 52;
Prim parameter used to get or set the health of the prim. Objects default to 0 health.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `52` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Caveats
* Does not make this object scannable as a [[DAMAGEABLE]] object. For that you will need to add [[on_damage]] or [[final_damage]] events to the script on the object which will mark it as being able to process damage.

## See Also
### Functions
* [[llGetHealth]]
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
### Constants
* [[OBJECT_HEALTH]]
### Articles
* [Combat2](https://wiki.secondlife.com/wiki/Category:LSL_Combat2)
