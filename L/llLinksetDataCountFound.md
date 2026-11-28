# [Function](functions): [[integer]] llLinksetDataCountFound( [[string]] pattern );
Returns the number of keys in the linkset datastore that match the regular expression pattern.

   * [[string]] **pattern** – Regular expression (regex) matching the keys to count.

**pattern** is a [Regular expression](https://en.wikipedia.org/wiki/Regular_expression).

## Examples
### Example 1
The following regular expression code can be used to count UUID keys. (Such as those use to identify user UUID)

```LSL
        integer numKeysFound = llLinksetDataCountFound("(?i)^[0-9a-f]{8}(-[0-9a-f]{4}){3}-[0-9a-f]{12}$",  0, 0);
```
### Example 2
The following code can also be used to count UUID keys in LinksetData memory.

```LSL
        integer numKeysFound = llLinksetDataCountFound("^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$",  0, 0);
```

## See Also
### Functions
* [[llLinksetDataAvailable]]
   * [[llLinksetDataCountKeys]]
   * [[llLinksetDataDelete]]
   * [[llLinksetDataDeleteFound]]
   * [[llLinksetDataFindKeys]]
   * [[llLinksetDataListKeys]]
   * [[llLinksetDataRead]]
   * [[llLinksetDataReset]]
   * [[llLinksetDataWrite]]
