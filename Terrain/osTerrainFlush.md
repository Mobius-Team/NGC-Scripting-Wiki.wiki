# [Function](functions): osTerrainFlush();
Function updates terrain changes to OpenSimulator database. This should be called after all the terrain-changes have been done to update Terrain Data. 

Used in conjunction with [[osSetTerrainHeight]]

|  |  |
| :---: | :---- |
| Threat Level | VeryLow |
| Permissions | `ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
 default
 {
    touch_start()
    {
       osSetTerrainHeight(40, 101, 21.4);
       osTerrainFlush();
    }
 }
```

## See Also
### Functions
   * [[osSetTerrainHeight]]

---
