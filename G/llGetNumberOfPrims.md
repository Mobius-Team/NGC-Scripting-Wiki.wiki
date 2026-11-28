# [Function](functions): [[integer]] llGetNumberOfPrims();
Returns an integer representing the total number of prims and seated avatars in the linkset containing the script.

## Caveats
* The number of prims returned also includes the number of avatars sitting on the object.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        llOwnerSay((string)llGetLinkNumber());
        llOwnerSay((string)llGetNumberOfPrims());
    }
}
```

## Notes
```LSL
// Returns the number of prims in the object, ignoring seated avatars
integer getNumberOfPrims(){
  if (llGetObjectPrimCount(llGetKey()) == 0 ) return llGetNumberOfPrims(); // attachment
  return llGetObjectPrimCount(llGetKey());   // non-attachment
}
```

## See Also
### Functions
* [[llGetObjectPrimCount]] – Returns the number of prims in any object.
   * [[llGetLinkNumber]] – Returns the link number of the prim the script is in.
