# [Function](functions): [[string]] llReplaceSubString( [[string]] src, [[string]] pattern, [[string]] replacement_pattern, [[integer]] count );
Returns a copy of src with count occurrences of pattern replaced by replacement_pattern. Setting count to 0 replaces all occurrences; positive counts process left-to-right, while negative counts process right-to-left.

   * [[string]] **src** – Original source string to search.
   * [[string]] **pattern** – Substring pattern to find and replace.
   * [[string]] **replacement_pattern** – New substring that replaces the pattern.
   * [[integer]] **count** – Maximum number of replacements to make (0 for all, positive for left-to-right, negative for right-to-left).

If **count** = 0, all matching substrings are replaced.  If **count** > 0, substrings are replaced starting from the left/beginning of **src**.   If **count** < 0, substrings are replaced starting from the right/end of **src**.

## Examples
### Example 1
```LSL
default
{
    state_entry()
    {
        string ex = "red foxes, red hens, red turnips";
        // Replace first 2 matches, starting from the left side
        ex = llReplaceSubString(ex, "red", "blue", 2);
        llSay(0, ex); // Should say "blue foxes, blue hens, red turnips"
    }
}
```
### Example 2
```LSL
default
{
    state_entry()
    {
        string ex = "red foxes, red hens, red turnips";
        // Replace first match, starting from the right side
        ex = llReplaceSubString(ex, "red", "green", -1);
        llSay(0, ex); // Should say "red foxes, red hens, green turnips"
    }
}
```
### Example 3
```LSL
default
{
    state_entry()
    {
        string ex = "red foxes, red hens, red turnips";
        // Replace all matches
        ex = llReplaceSubString(ex, "red", "yellow", 0);
        llSay(0, ex); // Should say "yellow foxes, yellow hens, yellow turnips"
    }
}
```

## See Also
### Functions
* [[llGetSubString]]
   * [[llDeleteSubString]]
   * [[llInsertString]]
   * [[llDeleteSubList]]
