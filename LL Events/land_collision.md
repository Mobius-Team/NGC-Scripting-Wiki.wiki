# [Event](events): land_collision( [[vector]] pos ){ ; }
Triggered in the root prim when a physical object or attached avatar is colliding with the ground at position pos.

* [[vector]] **pos** – Vector position of collision with the ground.

## Examples
### Example 1
```LSL
//Will die on collision with land.
default
{
     land_collision(vector pos)
     {
          llDie();
     }
}
```

## See Also
### Functions
* [[llGround]] – Gets the ground height
### Events
* [[land_collision_start]]
* [[land_collision_end]]
