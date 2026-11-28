# [Function](functions): [[key]] llGetKey();
Returns the key (UUID) of the prim containing the script.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llOwnerSay(llGetKey());
        llOwnerSay(llGetLinkKey(llGetLinkNumber()));
    }
}
```

## See Also
### Functions
* [[llGetLinkKey]]
   * [[llGetLinkNumber]]
