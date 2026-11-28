# [Function](functions): [[vector]] llList2Vector( [[list]] src, [[integer]] index );
Returns the vector value at index in the list src. Returns ZERO_VECTOR if the index is out of bounds or if the value cannot be type-cast.

   * [[list]] **src** – Source list containing the element of interest.
   * [[integer]] **index** – Zero-based index of the entry.

## Caveats
* When used to typecast from a string it will result in a [ZERO_VECTOR](https://wiki.secondlife.com/wiki/ZERO_VECTOR)
   * A true typecast will solve this: ([[vector]])[[llList2String]](src, index);
      * Unfortunately, if it was already a vector type, using [[llList2String]] will cause the decimal values to be truncated to six decimal places.
      * In any string representation of a vector such as [[llList2String]](src, index), or (string) llList2Vector (src, index), spaces are automatically added after the commas. When received by a [listen](https://wiki.secondlife.com/wiki/listen), make sure NOT to parse by spaces.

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
        while(++i)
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
