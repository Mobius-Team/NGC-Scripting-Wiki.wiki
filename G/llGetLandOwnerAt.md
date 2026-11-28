# [Function](functions): [[key]] llGetLandOwnerAt( [[vector]] pos );
Returns the key (UUID) of the land owner at the vector pos, or NULL_KEY if the land is public.

   * [[vector]] **pos** – Position vector in region coordinates.

If the land is in public domain `NULL_KEY` is returned. This land can be claimed by anyone with available tier. Land on the Preview grid is divvied out this way. Land on the main grid never enters public domain and is instead auctioned off by LL.

If the land is [group](https://wiki.secondlife.com/wiki/group)-owned, the group key is returned.

## Examples
### Example 1
```LSL
default {
    state_entry() {
        //llKey2Name does not work for groups, and it requires avatars to be on sim (owner is not known when absent tested 2019-06-10).
        //Actually printing the owner name (also for groups) is somewhat tricky - if you feel otherwise, please update this example.
        llOwnerSay("The land owner under this object is " + llKey2Name(llGetLandOwnerAt(llGetPos())) + ".");
    }
}
```

## See Also
### Functions
* [[llGetParcelDetails]]
