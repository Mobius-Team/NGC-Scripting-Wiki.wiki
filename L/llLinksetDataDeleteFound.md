# [Function](functions): [[list]] llLinksetDataDeleteFound( [[string]] pattern, [[string]] pass );
Deletes all keys in the linkset datastore that match the regular expression pattern, triggering a linkset_data event if the datastore changes. Protected keys are only deleted if their passphrase matches pass. Returns a list [num_deleted, num_failed_protected].

   * [[string]] **pattern** – Regular expression (regex) matching the keys to delete.
   * [[string]] **pass** – Optional passphrase required to delete matching protected keys.

**pattern** is a [Regular expression](https://en.wikipedia.org/wiki/Regular_expression).

## See Also
### Functions
* [[llLinksetDataAvailable]]
   * [[llLinksetDataCountFound]]
   * [[llLinksetDataCountKeys]]
   * [[llLinksetDataDelete]]
   * [[llLinksetDataFindKeys]]
   * [[llLinksetDataListKeys]]
   * [[llLinksetDataRead]]
   * [[llLinksetDataReset]]
   * [[llLinksetDataWrite]]
