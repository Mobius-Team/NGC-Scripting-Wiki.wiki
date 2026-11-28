# [Function](functions): [[integer]] llGetNumberOfSides();
Returns an integer representing the total number of sides (faces) of the prim containing the script.

See Face for more information about faces and the conditions that control the number of faces a prim will have.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // Set the hovertext to indicate the number of sides
        integer numOfSides = llGetNumberOfSides();
        llSetText( "I have " + (string)numOfSides + " sides.", <1,1,1>, 1 );
    }
}
```

## See Also
### Functions
* [[llGetLinkNumberOfSides]] – Get number of faces for a linked prim
