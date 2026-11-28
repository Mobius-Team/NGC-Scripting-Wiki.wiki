# [Function](functions): [[list]] llLinksetDataListKeys( [[integer]] start, [[integer]] count );
Returns an alphabetically sorted list of up to count keys from the linkset datastore, starting at index start (returns all keys if count \< 1).

   * [[integer]] **start** – Index of the first key to return.
   * [[integer]] **count** – Maximum number of keys to return (or less than 1 to retrieve all keys).

## Examples
### Example 1
The following code will list all the keys in a object. Only 1024 characters will be displayed due to limitations of [[llSay]].

```LSL
// Retrieving too many entries from LinksetData can trigger a stack or heap error if the number of entries exceeds the available memory.  Use with caution.

default
{
    state_entry()
    {
        llSay(0, llDumpList2String(llLinksetDataListKeys(0, 0), "\n"));
    }
}
```

## See Also
### Functions
* [[llLinksetDataAvailable]]
   * [[llLinksetDataCountFound]]
   * [[llLinksetDataCountKeys]]
   * [[llLinksetDataDelete]]
   * [[llLinksetDataDeleteFound]]
   * [[llLinksetDataFindKeys]]
   * [[llLinksetDataRead]]
   * [[llLinksetDataReset]]
   * [[llLinksetDataWrite]]
