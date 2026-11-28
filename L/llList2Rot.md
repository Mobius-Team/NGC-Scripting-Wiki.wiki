# [Function](functions): [[rotation]] llList2Rot( [[list]] src, [[integer]] index );
Returns the rotation value at index in the list src. Returns ZERO_ROTATION if the index is out of bounds or if the value cannot be type-cast.

   * [[list]] **src** – Source list containing the element of interest.
   * [[integer]] **index** – Zero-based index of the entry.

Please read [this intro of how to iterate over a list in LSL](https://wiki.secondlife.com/wiki/User:Kireji_Haiku/How_to_deal_with_lists_in_LSL).

## Caveats
* When used to typecast from a string it will result in a [ZERO_ROTATION](https://wiki.secondlife.com/wiki/ZERO_ROTATION)
   * A true typecast will solve this: ([[rotation]])[[llList2String]](src, index);
      * Unfortunately, if it was already a rotation type, using [[llList2String]] will cause the decimal values to be truncated to six decimal places.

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
   * [[llList2String]]
