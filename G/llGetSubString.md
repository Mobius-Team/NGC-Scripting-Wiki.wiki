# [Function](functions): [[string]] llGetSubString( [[string]] src, [[integer]] start_index, [[integer]] end_index );
Returns a copy of the substring from src within the inclusive codepoint range start_index..end_index. Negative indices count backward from the end of the string. If start_index is greater than end_index, the substring is the excluded range.

   * [[string]] **src** – Source string to slice.
   * [[integer]] **start_index** – Starting codepoint index (inclusive). Supports negative indexing.
   * [[integer]] **end_index** – Ending codepoint index (inclusive). Supports negative indexing.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        string word = "Hello!";
        llOwnerSay(llGetSubString(word, 0, 0));
        // Object: H
        llOwnerSay(llGetSubString(word, -1, -1));
        // Object: !
        llOwnerSay(llGetSubString(word, 2, 3));
        // Object: ll
    }
}
```
### Example 2
```LSL
// display SL time using a script without an 'if'
default
{
    state_entry()
    {
        // synchronise our clock to a fraction of a second
        float fnow = llGetWallclock();
        while (fnow == llGetWallclock() )   ;   // await a change in seconds

        llSetTimerEvent(1.0);
    }

    timer()
    {
        integer seconds = (integer) llGetWallclock();
        integer minutes = seconds / 60;
        seconds = seconds % 60;
        integer hours = minutes / 60;
        minutes = minutes % 60;

        string stringHours   = llGetSubString("0" + (string)hours,   -2, -1);
        string stringMinutes = llGetSubString("0" + (string)minutes, -2, -1);
        string stringSeconds = llGetSubString("0" + (string)seconds, -2, -1);

        string time = stringHours + ":" + stringMinutes + ":" + stringSeconds;

        llSetText(time, <1.0, 1.0, 1.0>, 1.0);
    }
}
```

## Notes
The counting of the characters starts at 0. Using 0,0 as start and end positions would return the first character only. Using negative numbers causes backwards counting, so -1 is shortform for the last character in a string. Ergo, using 0, -1 as start and end positions would return the entire string.

To ascertain how long a string is, use [[llStringLength]].

## See Also
### Functions
* [[llReplaceSubString]]
   * [[llDeleteSubString]]
   * [[llInsertString]]
### Articles
* [CombinedLibrary: str_replace](https://wiki.secondlife.com/wiki/Library_Combined_Library#str_replace)
