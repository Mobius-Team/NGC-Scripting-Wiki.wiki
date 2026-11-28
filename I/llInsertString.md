# [Function](functions): [[string]] llInsertString( [[string]] dst, [[integer]] index, [[string]] src );
Returns a copy of dst with src inserted at the given codepoint index.

   * [[string]] **dst** – Target destination string.
   * [[integer]] **index** – Codepoint index where insertion starts.
   * [[string]] **src** – Source string to insert.

i.e. unlike other somewhat similar string functions such as [[llGetSubString]] and [[llDeleteSubString]], you cannot use -1 for the counting with this function. You may use instead the function provided a bit further below.

## Examples
### Example 1
```LSL
llInsertString("input", 2, "put out")// returns "input output"
```

## Notes
This function will allow you to use a negative number as the position:

```LSL
string insertString(string destination, integer position, string str) {
    if (position < 0)
        if ((position += llStringLength(destination)) < 0)
            position = 0;
    return llInsertString(destination, position, str);
}
```

## See Also
### Functions
* [[llDeleteSubString]]
   * [[llGetSubString]]
   * [[llReplaceSubString]]
### Articles
* [Examples:](https://wiki.secondlife.com/wiki/Category:LSL_Examples) [str_replace](https://wiki.secondlife.com/wiki/Library_Combined_Library#str_replace) – Replace all instances of a string with another string in a target string
   * [Examples:](https://wiki.secondlife.com/wiki/Category:LSL_Examples) [SplitLine](https://wiki.secondlife.com/wiki/SplitLine) – Insert 'new line' escape codes at certain positions of a string
