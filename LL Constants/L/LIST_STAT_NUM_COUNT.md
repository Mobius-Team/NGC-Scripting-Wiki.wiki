# [Constant](constants): [[integer]] LIST_STAT_NUM_COUNT = 8;
Option used with [[llListStatistics]] to determine the count of float and integer elements in the list.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `8` |
| Used with | [[llListStatistics]] |

## Examples
### Example 1
```LSL
list mixedList = [5, 35.3, <1,2,3>, "42", "Hello"];
float num = llListStatistics( LIST_STAT_NUM_COUNT, mixedList );
//num == 2.0
```

## See Also
### Functions
* [[llListStatistics]]
