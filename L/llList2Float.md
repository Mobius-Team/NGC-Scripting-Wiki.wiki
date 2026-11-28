# [Function](functions): [[float]] llList2Float( [[list]] src, [[integer]] index );
Returns the float value at index in the list src. Returns 0.0 if the index is out of bounds or if the value cannot be type-cast.

   * [[list]] **src** – Source list containing the element of interest.
   * [[integer]] **index** – Zero-based index of the entry.

Please read [this intro of how to iterate over a list in LSL](https://wiki.secondlife.com/wiki/User:Kireji_Haiku/How_to_deal_with_lists_in_LSL).

## Caveats
* A string of hexadecimal notation (e.g. "0x12A") or scientific notation (e.g. "6.2e+1") will be parsed as float and contain the correct value.

## Examples
### Example 1
```LSL
// Best viewed in Chat History (ctrl-h)
default
{
    state_entry()
    {
        list my_list = ["a", 1, 2.0, <1,2,3>, <1,2,3,4>, llGetOwner()];
        integer i = ~llGetListLength(my_list);
        while (++i)
        {
            llOwnerSay("string=" + llList2String(my_list,i)
                        + "\n   integer=" + (string)llList2Integer(my_list,i)
                        + "\n   float=" + (string)llList2Float(my_list,i)
                        + "\n   vector=" + (string)llList2Vector(my_list,i)
                        + "\n   rot=" + (string)llList2Rot(my_list,i)
                        + "\n   key=" + (string)llList2Key(my_list,i) );
        }
    }
}
```

## See Also
### Functions
* [[llGetListEntryType]]
   * [[llList2Integer]]
   * [[llList2String]]
