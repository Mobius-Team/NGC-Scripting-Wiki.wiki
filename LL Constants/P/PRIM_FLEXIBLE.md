# [Constant](constants): [[integer]] PRIM_FLEXIBLE = 21;
Prim parameter to get or set the prim's flexible configuration.

integer boolean – [[TRUE]] enables, [[FALSE]] disables
integer softness – ranges from 0 to 3
float gravity – ranges from -10.0 to 10.0
float friction – ranges from 0.0 to 10.0
float wind – ranges from 0.0 to 10.0
float tension – ranges from 0.0 to 10.0
vector force

`[ PRIM_FLEXIBLE, boolean enabled, integer softness, float gravity, float friction, float wind, float tension, vector force ]`

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `21` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
### Events
* [[changed]] – -->
### Constants
<!---->
