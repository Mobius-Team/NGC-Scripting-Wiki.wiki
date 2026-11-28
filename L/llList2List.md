# [Function](functions): [[list]] llList2List( [[list]] src, [[integer]] start_index, [[integer]] end_index );
Returns a new list containing the subset of entries from src within the inclusive range specified by the start and end indices. Negative indices count backward from the end.

   * [[list]] **src** – Source list to slice.
   * [[integer]] **start_index** – Zero-based start index (inclusive).
   * [[integer]] **end_index** – Zero-based end index (inclusive).

## Examples
### Example 1
```LSL
list numbers = [1, 2, 3, 4, 5];
default
{
    state_entry()
    {
        integer index = llListFindList(numbers, [3]);
        if (index != -1)
        {
            list three_four = llList2List(numbers, index, index + 1);
            llOwnerSay(llDumpList2String(three_four, ","));
            // Object: 3,4
        }
    }
}
```
### Example 2
```LSL
default
{
    state_entry()
    {
        //as shown below, there is no way to achieve a "wraparound" order of list elements [8,9,0,1]
        
        list NUMBERS = [0,1,2,3,4,5,6,7,8,9];
        list L2L;
        L2L = llList2List(NUMBERS, 8, 1); // [0,1,8,9]
        L2L = llList2List(NUMBERS, 8,-9); // [0,1,8,9]
        L2L = llList2List(NUMBERS,-2,-9); // [0,1,8,9]
        L2L = llList2List(NUMBERS,-2, 1); // [0,1,8,9]
    }
}
```

## See Also
### Functions
* [[llList2ListStrided]] – Similar function for strided lists.
   * [[llDeleteSubList]]
   * [[llListInsertList]]
   * [[llListReplaceList]]
