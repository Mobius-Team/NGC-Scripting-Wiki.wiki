# [Function](functions): llOffsetTexture( [[float]] u, [[float]] v, [[integer]] face );
Sets the texture horizontal (u) and vertical (v) offsets for the chosen face. If face is ALL_SIDES, offsets all faces.

   * [[float]] **u** – Horizontal (U) offset, typically in the interval [-1.0, 1.0].
   * [[float]] **v** – Vertical (V) offset, typically in the interval [-1.0, 1.0].
   * [[integer]] **face** – Face number or ALL_SIDES.

## Caveats
   * This function causes the script to sleep for 0.2 seconds.

## Examples
### Example 1
```LSL
//Offsets the textures on 6 sides
float offset;
default
{
    state_entry()
    {
        integer i;
        
        for( i = 1; i < 7; i++ )
        {
            offset = offset + .1;
            llOffsetTexture( (float)offset, (float)offset, i);
        }
    }
}
```

## Notes
If you use `vector offsetVec = [[llGetTextureOffset]]()` to get the vector of the current offset, then `u = offsetVec.x` and `v = offsetVec.y`

## See Also
### Functions
* [[llGetTextureOffset]] – Returns a vector in the form
