# [Function](functions): [[key]] llGetCreator();
Returns the key (UUID) of the prim's original creator.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        key owner = llGetOwner();
        key creatorThisPrim = llGetCreator();

        llSay(0, "The creator of this prim has the key '"+(string)creatorThisPrim + "'.");
        llSay(0, "My owner has the key '" + (string)owner + "'.");
    }
}
```

## See Also
### Functions
* [[llGetInventoryCreator]]
   * [[llGetOwner]]
