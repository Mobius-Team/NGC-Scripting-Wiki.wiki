# [Function](functions): [[list]] llCSV2List( [[string]] src );
Parses the comma-separated string src and returns it as a list.

   * [[string]] **src** – String of comma-separated values to parse.

### Vectors & Rotations

Anything between "<" and ">" is considered a single value regardless of the existence of a comma between. 

This ensures that [[vector]]s and [[rotation]]s get treated as a single value, with no additional cleanup needed afterward.

Note, though, that for every "<" there needs to be a corresponding ">" or it will consume the rest of the string. For example,

### Types

The function makes no assumptions about what the list entry types should be, all elements in the resulting list will be strings. It is important to know that the llList2* functions implicit typecasts do not work the same as explicit typecast. The following table gives code examples for each type that will yield the best results.

| Target | Code | Description |
| :--- | :--- | :--- |
| [[integer]] | `(integer)[[llList2String]](mlist, mint)` | [[llList2Integer]] does not support the hex format |
| [[float]] | `(float)[[llList2String]](mlist, mint)` | [[llList2Float]] does not support the scientific or hexadecimal notations |
| [[string]] | `[[llList2String]](mlist, mint)` | Always Safe |
| [[key]] | `[[llList2Key]](mlist, mint)` | Always Safe |
| [[vector]] | `(vector)[[llList2String]](mlist, mint)` | [[llList2Vector]] will return a zero vector |
| [[rotation]] | `(rotation)[[llList2String]](mlist, mint)` | [[llList2Rot]] will return a zero rotation |

### Whitespace

[[llCSV2List]] consumes the first leading space from all values :

```LSL
list tmp = llCSV2List("first , second , third");
//returns ["first ","second ","third"]
//not ["first "," second "," third"]
```

To convert a list into a comma-separated string use [[llList2CSV]].

Do not confuse this function with the [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) format, it is *not* the CSV format.

## Caveats
* If a "<" does not have a matching ">", the remainder of the string will be a single value, even if the "<" is in the middle of the value, see [Vectors & Rotations](https://wiki.secondlife.com/wiki/#Vectors_&_Rotations) for further details.
* All items in the returned list are strings.
* If an empty string is parsed, the result will a list containing an empty string: [""] (not an empty list).
* When used with lists that are generated based off assets in inventory, [[llCSV2List]] should not be used, as inventory assets can contain commas as part of their names.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        string csv = "first,second,third";
        list my_list = llCSV2List(csv);
        llOwnerSay("CSV: " + csv);
        integer i;
        integer num_list=llGetListLength(my_list);
        for (i=0; i<num_list; ++i)
        {
            llOwnerSay("my_list[" + (string)i + "]: " + llList2String(my_list,i));
        }
    }
}
```

## Notes
To use separators other than commas (especially if you can't predict when a user might have sneaked a comma into data they supply the script), use [[llParseString2List]] instead, which allows you to specify separators other than commas. [[llParseString2List]] unfortunately does not support the special parsing required for handling rotations and vectors, nor does it consume leading and trailing whitespace.

## See Also
### Functions
* [[llList2CSV]]
   * [[llDumpList2String]]
   * [[llParseString2List]]
   * [[llParseStringKeepNulls]]
### Articles
* [Typecast](https://wiki.secondlife.com/wiki/Typecast)
