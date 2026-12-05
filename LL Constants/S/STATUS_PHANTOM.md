# [Constant](constants): [[integer]] STATUS_PHANTOM = 0x10;
Status flag (default [[FALSE]]) that makes the entire object phantom/non-colliding when set to [[TRUE]], allowing avatars and objects to pass through it. It is a good idea to use this for most objects that move or rotate, but are non-physical. It is also useful for simulating volumetric lighting.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x10` (16) |
| Used with | [[llGetStatus]], [[llSetStatus]] |

## Examples
### Example 1
A simple "secret" door. The object will turn un-solid (phantom) when the owner collides with it. So, if this script is in a prim that is part of your wall, it will allow only you to pass through.

```LSL
default
{ // Triggered when objects (including avatars) collide with the object containing this script
    collision_start(integer nd)
    {
        while(nd)
        { // Cycle through the detected keys of those objects that collided this time checking if each is the owner.
            if(llDetectedKey(--nd) == llGetOwner())
                llSetStatus(STATUS_PHANTOM, TRUE); // Become un-solid
        }
    }
    collision_end(integer nd)
    {
        if(llGetStatus(STATUS_PHANTOM)) // If the object is un-solid
            llSetStatus(STATUS_PHANTOM, FALSE); // Set the object solid.
    }
}
```

## See Also
### Functions
* [[llSetStatus]]
* [[llGetStatus]]
