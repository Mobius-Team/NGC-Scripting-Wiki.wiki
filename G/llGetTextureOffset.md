# [Function](functions): [[vector]] llGetTextureOffset( [[integer]] face );
Returns a vector containing the texture offsets of face in the X (horizontal U) and Y (vertical V) components (Z is unused).

   * [[integer]] **face** – Face number or ALL_SIDES.

## Examples
### Example 1
```LSL
//Tells the owner the texture offset on all sides
default
{
    state_entry()
    {
        integer i = 0;
        integer max = llGetNumberOfSides();
        while(i < max)
        {
            llSay(0,"Face "+(string)i+" texture offset is " + (string)llGetTextureOffset(i));
            ++i;
        }
    }
}
```
### Example 2
```LSL
vector offsetVec = llGetTextureOffset(0);
float u = offsetVec.x;
float v = offsetVec.y;
// z is not used.
```

## See Also
### Functions
* [[llOffsetTexture]]
   * [[llGetNumberOfSides]]
