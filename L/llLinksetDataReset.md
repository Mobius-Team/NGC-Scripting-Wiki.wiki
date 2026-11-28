# [Function](functions): llLinksetDataReset();
Deletes all keys from the linkset datastore, triggering a linkset_data event.

## Caveats
llLinksetDataReset removes all keys. Even those that were created by llLinksetDataWriteProtected.

## Examples
### Example 1
The following code will delete all the keys in a object.

```LSL
// Removes all the keys in linksetdata without a saving throw.
// Warning: This will delete in password protected keys and is irreversible.
// -- Madi Melodious --

default
{
    state_entry()
    {
       llLinksetDataReset();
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
   * [[llLinksetDataListKeys]]
   * [[llLinksetDataRead]]
   * [[llLinksetDataWrite]]
### Events
* [linkset_data](https://wiki.secondlife.com/wiki/linkset_data)
