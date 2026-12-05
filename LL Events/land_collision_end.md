# [Event](events): land_collision_end( [[vector]] pos ){ ; }
Triggered in the root prim when a physical object or attached avatar stops colliding with the ground at position pos.

* [[vector]] **pos** – Vector position of the last ground collision.

## Examples
### Example 1
```LSL
default
{
    land_collision_start(vector pos)
    {
        llOwnerSay("Colliding with land.");
    }
    land_collision_end(vector pos)
    {
        llOwnerSay("Stopped colliding with land.");
    }
}
```

## See Also
### Functions
* [[llGround]] – Gets the ground height
### Events
* [[land_collision_start]] – transition to starting land collision
* [[land_collision]]
