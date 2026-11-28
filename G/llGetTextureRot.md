# [Function](functions): [[float]] llGetTextureRot( [[integer]] face );
Returns a float representing the texture rotation angle (in radians) on face.

   * [[integer]] **face** – Face number or ALL_SIDES.

## Examples
### Example 1
```LSL
//Tells the owner the texture rotation on all sides
default
{
    state_entry()
    {
        integer i = 0;
        integer max = llGetNumberOfSides();
        while(i < max)
        {
            llSay(0,"Face "+(string)i+" texture rotation is " + (string)llGetTextureRot(i));
            ++i;
        }
    }
}
```

## See Also
### Functions
* [[llRotateTexture]]
   * [[llGetNumberOfSides]]
