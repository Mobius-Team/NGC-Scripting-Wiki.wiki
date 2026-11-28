# [Function](functions): [[string]] llGetTexture( [[integer]] face );
Returns a string representing the Blinn-Phong diffuse texture on face (returns the inventory name if it is a texture in the prim's inventory, or its key UUID otherwise).

   * [[integer]] **face** – Face number or ALL_SIDES.

If the texture is in the prim's inventory, the return value is the inventory name, otherwise the returned value is the texture [UUID](https://wiki.secondlife.com/wiki/UUID).

## Caveats
* is returned when the owner does not have full permissions to the object and the texture is not in the prim's inventory.
* The white texture from the texture picker is "[5748decc-f629-461c-9a36-a35a221fe21f](https://wiki.secondlife.com/wiki/TEXTURE_BLANK)"
* The default texture (plywood) is "[89556747-24cb-43ed-920b-47caed15465f](https://wiki.secondlife.com/wiki/TEXTURE_PLYWOOD)"

## Examples
### Example 1
```LSL
//Tells (on chat) the texture keys / texture names on 6 sides
default
{
    state_entry()
    {
        integer i = 0;
        integer max = llGetNumberOfSides();
        while(i < max)
        {
            llSay(0,"Side " + (string)i + " texture is: " + (string)llGetTexture(i));
            ++i;
        }
    }
}
```

## See Also
### Functions
* PrimitiveParams – [PRIM_TEXTURE](https://wiki.secondlife.com/wiki/PRIM_TEXTURE)
   * [[llSetTexture]]
   * [[llSetLinkTexture]] – Sets link's texture
   * [[llGetNumberOfSides]] – Gets the number of faces on the prim
