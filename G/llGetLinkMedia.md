# [Function](functions): [[list]] llGetLinkMedia( [[integer]] link, [[integer]] face, [[list]] params );
Returns a list containing the media parameters of the specified face on the linked prim link, retrieved in the order requested by params.

   * [[integer]] **link** – Link number (1 for root, >1 for children) or a LINK_* flag.
   * [[integer]] **face** – Face number (side) of the prim.
   * [[list]] **params** – A list of PRIM_MEDIA_* property constants to retrieve values for.

Returns an empty list if no media exists on the face(s).

## Notes
```LSL
list GetLinkMedia(integer link, integer face, list input)
{//Returns a list that can be fed to llSetLinkMedia or llSetPrimMediaParams
    list output;
    integer c = ~llGetListLength(input);
    while((c = - ~c))
    {
        list flag = llList2List(input, c, c);
        output += flag + llGetLinkMedia(link, face, flag);
    }
    if(output == input)
        return [];
    return output;
}
```

## See Also
### Functions
* [[llGetPrimMediaParams]]
   * [[llSetLinkMedia]]
   * [[llClearLinkMedia]]
