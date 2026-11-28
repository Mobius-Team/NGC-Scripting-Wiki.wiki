# [Function](functions): [[float]] llGetAlpha( [[integer]] face );
Returns a float representing the Blinn-Phong alpha (transparency) of face. If face is ALL_SIDES, returns the mean average of all faces.

   * [[integer]] **face** – Face number or ALL_SIDES.

Otherwise the return is in the range [0, 1], with 0.0 being fully transparent and 1.0 being fully solid.

## Examples
### Example 1
```LSL
//Tells the owner the alpha on all sides
default
{
    state_entry()
    {
        integer i = 0;
        integer max = llGetNumberOfSides();
        while(i < max)
        {
            llSay(0,"Face "+(string)i+" alpha is " + (string)llGetAlpha(i));
            ++i;
        }
    }
}
```

## Notes
```LSL
float AveragePrimAlpha()
{//Since this is so simple you may just want to inline it instead of including the function.
    return (llGetAlpha(ALL_SIDES) / llGetNumberOfSides());
}
```

```LSL
//if face 0 is "transparent" then make the prim "visible"
if (llGetAlpha(0))  ;
else llSetAlpha(1.0, ALL_SIDES);
```

## See Also
### Functions
* [[llSetAlpha]] – Sets the prim's alpha
   * [[llGetColor]] – Gets the prim's color
   * [[llSetColor]] – Sets the prim's color
   * [[llSetLinkColor]] – Sets link's color
   * [[llSetLinkAlpha]] – Sets link's alpha
   * [[llGetNumberOfSides]] – Gets the number of faces on the prim
