# [Constant](constants): [[integer]] PRIM_PHYSICS_SHAPE_TYPE = 30;
Prim parameter used to get or set the type of shape the physics engine uses for the prim ([[PRIM_PHYSICS_SHAPE_NONE]], _PRIM, or _CONVEX). Mainly used for physics optimization.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `30` |
| Used with | [[llGetLinkPrimitiveParams]], [[llGetPrimitiveParams]], [[llSetLinkPrimitiveParams]], [[llSetLinkPrimitiveParamsFast]], [[llSetPrimitiveParams]] |

## Notes
Modern physics engines achieve real-time results (as opposed to slower than real-time results) by approximating and simplifying the shapes. This means the shape that client displays on the screen is much more complicated than the shape the physics engine works with (with the exception of basic shapes like cubes or prisms). This flag gives the scripter some control over how the prim is treated by the physics engine.

## See Also
### Functions
* [[llGetPrimitiveParams]]
* [[llGetLinkPrimitiveParams]]
* [[llSetPrimitiveParams]]
* [[llSetLinkPrimitiveParams]]
* [[llSetLinkPrimitiveParamsFast]]
### Articles
* [Physics Optimization](https://wiki.secondlife.com/wiki/Physics_Optimization)
* [Best practices for creating efficient collision volumes](http://community.secondlife.com/t5/English-Knowledge-Base/Best-practices-for-creating-efficient-collision-volumes/ta-p/984115) – A really good article that explains how collisions work.
