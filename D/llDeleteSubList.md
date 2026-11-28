# [Function](functions): [[list]] llDeleteSubList( [[list]] src, [[integer]] start_index, [[integer]] end_index );
Returns a copy of the list src with the slice from start_index to end_index (inclusive) removed. Negative indices count backward from the end of the list. If start_index is greater than end_index, the deletion excludes the specified range.

   * [[list]] **src** – Source list to copy and modify.
   * [[integer]] **start_index** – Starting index of the slice to remove (inclusive).
   * [[integer]] **end_index** – Ending index of the slice to remove (inclusive).

While the function result is different than **src**, **src** is not modified, remember to use or store the result of this function.

The opposite function would be [[llListInsertList]].

## Examples
### Example 1
```LSL
src = llDeleteSubList( src, start, end )
```
### Example 2
```LSL
default
{
    state_entry()
    {
        // Create a list of names
        list names = ["Anthony", "Bob", "Charlie", "Diane", "Edgar", "Gabriela"];
        
        // Now let's remove values at position 1 through 2.
        names = llDeleteSubList(names, 1, 2);

        // Result:
        // list names = ["Anthony", "Diane", "Edgar", "Gabriela"];
        
        // Now let's use an start number higher then our end number
        names = llDeleteSubList(names, 3, 1);
        
        // Result:
        // list names = ["Edgar"];
        // If start number higher then our end number, then we should imagine that the start and the end are missing before start and end.
        // Imagine it should be FROM_THE_LISTSTART_CUT: start, AND_FROM_THE_LISTEND_CUT: end ... more or less :))
        // names = llDeleteSubList(names, 3 -> , <- 1);

    }
}
```

## See Also
### Functions
* [[llListInsertList]]
   * [[llListReplaceList]]
   * [[llList2List]]
