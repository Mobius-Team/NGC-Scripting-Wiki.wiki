# [Function](functions): [[string]] llGetRenderMaterial( [[integer]] face );
Returns a string representing the render material on face (returns the inventory name if it is in the prim's inventory, or its key UUID otherwise).

   * [[integer]] **face** – Face number or ALL_SIDES.

If the Material is in the prim's inventory, the return value is the inventory name, otherwise the returned value is the Material [UUID](https://wiki.secondlife.com/wiki/UUID).

## Caveats
* is returned when the owner does not have full permissions to the object and the Material is not in the prim's inventory.

## Examples
### Example 1
```LSL
//Tells (on chat) the Material keys / Material names on 6 sides
default
{
    state_entry()
    {
        integer i = 0;
        integer max = llGetNumberOfSides();
        while(i < max)
        {
            llSay(0,"Side " + (string)i + " Material is: " + (string)llGetRenderMaterial(i));
            ++i;
        }
    }
}
```

## See Also
### Functions
* PrimitiveParams – [PRIM_RENDER_MATERIAL](https://wiki.secondlife.com/wiki/PRIM_RENDER_MATERIAL)
   * [[llSetRenderMaterial]]
   * [[llSetLinkRenderMaterial]] – Sets link's Material
   * [[llGetNumberOfSides]] – Gets the number of faces on the prim
