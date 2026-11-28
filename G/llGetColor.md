# [Function](functions): [[vector]] llGetColor( [[integer]] face );
Returns the Blinn-Phong RGB color vector of face (values between 0.0 and 1.0). If face is ALL_SIDES, returns the mean average of all faces.

   * [[integer]] **face** – Face number or ALL_SIDES.

## Examples
### Example 1
```LSL
// Tells the owner the color on all sides
default
{
    state_entry()
    {
        integer i = 0;
        integer max = llGetNumberOfSides();
        while(i < max)
        {
            llOwnerSay("Face " + (string) i + " color is " + (string) llGetColor(i));
            ++i;
        }
    }
}
```

## See Also
### Functions
* [[llGetAlpha]] – Gets the prim's alpha
   * [[llSetAlpha]] – Sets the prim's alpha
   * [[llSetColor]] – Sets the prim's color
   * [[llSetLinkColor]] – Sets link's color
   * [[llSetLinkAlpha]] – Sets link's alpha
   * [[llGetNumberOfSides]] – Gets the number of faces on the prim
