# [Function](functions): llCollisionSprite( [[string]] impact_sprite );
![Deprecated](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Deprecated.png)
Suppresses default collision sprites and replaces them with impact_sprite (which must be in the prim's inventory). Supply an empty string to only suppress collision sprites.

   * [[string]] **impact_sprite** – UUID of a texture, the name of a texture in the prim's inventory, or an empty string to suppress sprites.

To suppress the collision sprite all together, just use an empty string as the value for **impact_sprite**

## Caveats
   * This function is deprecated.

## See Also
### Functions
* [[llCollisionFilter]]
   * [[llCollisionSound]]
### Events
* [collision_start](https://wiki.secondlife.com/wiki/collision_start)
   * [collision](https://wiki.secondlife.com/wiki/collision)
   * [collision_end](https://wiki.secondlife.com/wiki/collision_end)
