# [Constant](constants): [[string]] NAK = \n\x15\n;
Value returned by [[llGetNotecardLineSync]] and [[llFindNotecardTextSync]] (as a single-entry list) when the notecard is not in the region's cache. Equal to an ASCII NAK surrounded by newlines (codes 10, 21, 10).

|  |  |
| :---: | :---- |
| Type | [[string]] |
| Value | `"\n\x15\n"` |
| Used with | [[llFindNotecardTextSync]], [[llGetNotecardLineSync]] |

## Notes
NAK is an acronym that stands for "Negative AcKnownledgement".

## See Also
### Functions
* [[llGetNotecardLineSync]]
