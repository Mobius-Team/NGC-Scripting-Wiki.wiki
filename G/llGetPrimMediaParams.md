# [Function](functions): [[list]] llGetPrimMediaParams( [[integer]] face, [[list]] params );
Returns a list containing the media parameters of the specified face, retrieved in the order requested by params. Returns an empty list if no media exists on the face.

   * [[integer]] **face** – Face number (side) of the prim.
   * [[list]] **params** – A list of PRIM_MEDIA_* property constants to retrieve values for.

Returns an empty list if no media exists on the face.

## Caveats
   * This function causes the script to sleep for 1 second.

## Notes
```LSL
list GetPrimMediaParams(integer face, list input)
{//Returns a list that can be fed to llSetLinkMedia or llSetPrimMediaParams
    list output;
    integer c = ~llGetListLength(input);
    while((c = - ~c))
    {
        list flag = llList2List(input, c, c);
        output += flag + llGetLinkMedia(LINK_THIS, face, flag);
    }
    if(output == input)
        return [];
    return output;
}
```

## See Also
### Functions
* [[llGetLinkMedia]]
   * [[llSetPrimMediaParams]]
   * [[llSetLinkMedia]]
   * [[llClearPrimMedia]]
   * [[llClearLinkMedia]]
