# [Function](functions): [[string]] llLinksetDataRead( [[string]] name );
Returns the value of the unprotected key name from the linkset datastore. Returns an empty string if the key is not found or is protected.

   * [[string]] **name** – Name of the key to read.

## Caveats
* While LSL scripts use  encoding for strings resulting in 2 bytes per character for codepoints up to U+FFFF or 4 bytes otherwise, linkset data uses  for a more varying encoding size (1 byte up to codepoint U+7F, 2 bytes up to U+7FF, 3 bytes up to U+FFFF and 4 bytes otherwise). Although a niche concern, this can result in strings not having an immediately obvious size and in very constrained situations, possibly not fit in script memory/linkset data.

## See Also
### Functions
* [[llLinksetDataAvailable]]
   * [[llLinksetDataCountFound]]
   * [[llLinksetDataCountKeys]]
   * [[llLinksetDataDelete]]
   * [[llLinksetDataDeleteFound]]
   * [[llLinksetDataFindKeys]]
   * [[llLinksetDataListKeys]]
   * [[llLinksetDataReset]]
   * [[llLinksetDataWrite]]
