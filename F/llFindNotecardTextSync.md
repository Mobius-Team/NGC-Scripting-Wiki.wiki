# [Function](functions): [[list]] llFindNotecardTextSync( [[string]] name, [[string]] pattern, [[integer]] start, [[integer]] count, [[list]] options );
Synchronously searches the notecard name in the region's cache for matches of pattern, without raising a dataserver event. Returns a strided list of the form [line, column, length, ...] with one stride per match, a list containing NAK if the notecard is not cached, or an empty list if there are no matches.

   * [[string]] **name** – Name of the notecard in the prim's inventory, or a UUID.
   * [[string]] **pattern** – Regular expression pattern to search for.
   * [[integer]] **start** – Index of the first match to return.
   * [[integer]] **count** – Maximum number of matches to return (if 0, returns the first 64 matches).
   * [[list]] **options** – A list of options to control the search (currently unused, should be []).

Searches the text of a cached notecard for lines containing the given pattern. If the notecard is not in the cache, returns a list containing a single [NAK](https://wiki.secondlife.com/wiki/NAK), otherwise a list of matches of the pattern in the notecard. If no matches are found, or the notecard contains embedded items, an empty list is returned.

Every match in the notecard is represented as a sequence of three integers:

```LSL
[integer row, integer column, integer length]
```

In other words the returned list has a stride of 3. A maximum of 64 matches are returned, resulting in a maximum list length of 192.

If the notecard does not exist, returns a list containing a single [NAK](https://wiki.secondlife.com/wiki/NAK) and the script will shout an error on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL) (but the script continues to run).

If there is an error in the regular expression, returns an empty list and the script will shout an error on [DEBUG_CHANNEL](https://wiki.secondlife.com/wiki/DEBUG_CHANNEL) (but the script continues to run).

Notecards are cached into a fixed-size buffer, with the oldest (least-recently read) notecard getting removed first. It is not safe to assume a notecard has been previously cached. Data for a previously cached notecard may be dropped from the cache at any time, especially on a busy server.

Returns a list containing only [NAK](https://wiki.secondlife.com/wiki/NAK) if the notecard is not cached.

## Caveats
* If notecard contains embedded inventory items (such as textures and landmarks), an empty list will be returned, regardless of the search string.
* No more than 64 matches are returned.

## See Also
### Functions
* [[llGetNumberOfNotecardLines]]
   * [[llGetNotecardLine]]
   * [[llGetNotecardLineSync]]
