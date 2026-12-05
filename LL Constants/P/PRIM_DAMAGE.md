# [Constant](constants): [[integer]] PRIM_DAMAGE = 51;
Prim parameter used to get or set the damage amount and damage type delivered by the prim on collision.

`[ PRIM_DAMAGE, float damage, integer damage_type ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `51` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Caveats
* Collideable damage as set via [[llSetDamage]], [[PRIM_DAMAGE]], and [[REZ_DAMAGE]] is limited to 100 maximum

## See Also
### Functions
* [[llSetDamage]]
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
### Constants
* [[REZ_DAMAGE]]
* [[REZ_DAMAGE_TYPE]]
* [[OBJECT_DAMAGE]]
* [[OBJECT_DAMAGE_TYPE]]
### Articles
* [Combat2](https://wiki.secondlife.com/wiki/Category:LSL_Combat2)
