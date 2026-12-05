# [Constant](constants): [[integer]] PRIM_MATERIAL_LIGHT = 7;
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Deprecated prim material constant. Light is now a face property instead of a prim property; equivalent functionality is achieved using [PRIM_FULLBRIGHT, [[ALL_SIDES]], TRUE].

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `7` |

## Caveats
* This constant is deprecated; use [[PRIM_FULLBRIGHT]] instead.

## See Also
### Functions
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llGetPrimitiveParams]]
### Events
* [[changed]]
