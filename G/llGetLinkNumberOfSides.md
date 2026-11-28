# [Function](functions): [[integer]] llGetLinkNumberOfSides( [[integer]] link );
Returns an integer representing the number of sides (faces) of the linked prim specified by link.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.

See Face for more information about faces and the conditions that control the number of faces a prim will have.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        // Tell the owner the number of sides on the root prim
        integer numOfSides = llGetLinkNumberOfSides(LINK_ROOT);
        llOwnerSay( "The root prim has " + (string) numOfSides + " sides." );
    }
}
```

## See Also
### Functions
* [[llGetNumberOfSides]]
   * [[llSetLinkColor]]
   * [[llSetLinkTexture]]
