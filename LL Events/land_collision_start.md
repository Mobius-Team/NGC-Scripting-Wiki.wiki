# [Event](events): land_collision_start( [[vector]] pos ){ ; }
Triggered in the root prim when a physical object or attached avatar first begins colliding with the ground at position pos.

* [[vector]] **pos** – Vector position of collision with the ground.

## Examples
### Example 1
```LSL
//Put script into physical object and drop to ground.  It will say position of initial impact.
default
{
     land_collision_start( vector pos )
    {
       llOwnerSay("Land collision at: "+(string) pos.x + ","+(string) pos.y+","+(string)pos.z);
    }
}
```

## See Also
### Functions
* [[llGround]] – Gets the ground height
### Events
* [[land_collision]]
* [[land_collision_end]]
