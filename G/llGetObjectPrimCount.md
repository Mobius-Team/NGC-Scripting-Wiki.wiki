# [Function](functions): [[integer]] llGetObjectPrimCount( [[key]] prim );
Returns an integer representing the total number of prims in the object containing the specified prim.

   * [[key]] **prim** – UUID of the prim in the same region.

Avatars sitting on the object are not counted. Zero is returned if **prim**: (A) is not found, (B) is part of an attachment, or (C) is not a prim.

## Caveats
* This cannot be used to detect if an avatar is seated (by checking for a non-zero return), use [[llGetAgentInfo]] instead.
* The prim count for attachments are not returned. If possible use [[llGetNumberOfPrims]] instead.

## Examples
### Example 1
```LSL
default
{
    touch_start(integer num)
    {
        integer prims = llGetObjectPrimCount(llGetKey());
        if (prims == 0)
        {
            // llGetObjectPrimCount returns zero for attachments.
            prims = llGetNumberOfPrims();
            // Avatars can't sit on attachments so this is ok.
        }
        llOwnerSay("This object has "
                    + (string)prims
                    + " prims and "
                    + (string)(llGetNumberOfPrims() - prims)
                    + " avatars.");
    }
}
```

## See Also
### Functions
* [[llGetNumberOfPrims]] – Returns the number of prims in the current object.
   * [[llGetObjectLinkKey]] – Returns the key of the link in the linkset an object.
