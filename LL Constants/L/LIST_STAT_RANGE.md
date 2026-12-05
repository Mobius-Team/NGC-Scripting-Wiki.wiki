# [Constant](constants): [[integer]] LIST_STAT_RANGE = 0;
Option used with [[llListStatistics]] to calculate the range (maximum value minus minimum value) of the list.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0` |
| Used with | [[llListStatistics]] |

## Examples
### Example 1
```LSL
float range = llListStatistics( LIST_STAT_RANGE, numList );
```
### Example 2
```LSL
float max = llListStatistics( LIST_STAT_MAX, numList );
float min = llListStatistics( LIST_STAT_MIN, numList );
float range = max - min;
```

## See Also
### Functions
* [[llListStatistics]]
### Events
* [[changed]] – -->
### Constants
<!---->
