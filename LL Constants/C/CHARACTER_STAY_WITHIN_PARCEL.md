# [Constant](constants): [[integer]] CHARACTER_STAY_WITHIN_PARCEL = 15;
![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png)
Determines whether a character is restricted to its starting parcel (default is [[FALSE]]). If [[TRUE]], parcel boundaries act as one-way obstacles; the character cannot voluntarily leave and pathfinding behaviors (wander, flee, evade, pursue) will only choose goal points within the parcel. If pushed out, it can re-enter but cannot voluntarily leave again.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `15` |
| NGC | Not defined in NGC / OpenSimulator |
| Used with | [[llCreateCharacter]], [[llUpdateCharacter]] |

## See Also
### Functions
* [[llCreateCharacter]]
* [[llUpdateCharacter]]
