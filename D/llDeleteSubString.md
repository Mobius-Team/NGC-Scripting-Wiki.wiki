# [Function](functions): [[string]] llDeleteSubString( [[string]] src, [[integer]] start_index, [[integer]] end_index );
Returns a copy of the string src with the characters from start_index to end_index (inclusive) removed. Negative indices count backward from the end of the string. If start_index is greater than end_index, the deletion excludes the specified range.

   * [[string]] **src** – Source string to modify.
   * [[integer]] **start_index** – Starting codepoint index of the substring to remove (inclusive). Supports negative indexing.
   * [[integer]] **end_index** – Ending codepoint index of the substring to remove (inclusive). Supports negative indexing.

Characters at positions **start** and **end** are removed.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        string ex = "abcdefghi";
        llDeleteSubString(ex, 4, 7); //Incorrect!
    }
}
```
### Example 2
```LSL
default
{
    state_entry()
    {
        string ex = "abcdefghi";
        ex = llDeleteSubString(ex, 4, 7); //Correct
        llSay(0, ex); //Would say "abcdi"
    }
}
```
### Example 3
```LSL
//-- special case
default
{
    state_entry()
    {
        string ex = "abcdefghi";
        llSay( 0, llDeleteSubString(ex, 4, 7) ); //Would say "abcdi"
        //-- acceptable if you do NOT want to change the contents of 'ex', only the output
    }
}
```

## Notes
Indexes start at zero, the index of the first character is zero. Using 0,0 as start and end positions would delete the first character only. Negative indexes count from the far end of the string towards the beginning, so -1 is short form for the last character in a string. Positive and negative indexes can be mixed so using 0, -1 as start and end positions would delete the entire string.

To ascertain how long a string is, use [[llStringLength]].

Granted, wondering how to use this can be bewildering at times: with random text strings being handled by your script, you may wonder how you can know what positions you should be starting and ending the deletion at. [[llSubStringIndex]] is the preferred method of finding a string in a string but it can be a rather involved process. If the user just wants to remove all occurrences of a string from a string they may wish to consider simply using Strife Onizuka's [str_replace](https://wiki.secondlife.com/wiki/Library_Combined_Library#str_replace) function instead, to looks for a value without having to know where it starts and ends, and replacing it with "".

## See Also
### Functions
* [[llGetSubString]]
   * [[llReplaceSubString]]
   * [[llInsertString]]
   * [[llDeleteSubList]]
### Articles
* [CombinedLibrary: str_replace](https://wiki.secondlife.com/wiki/Library_Combined_Library#str_replace)
