# [Function](functions): [[string]] osGetGridHomeURI();
Returns the current grid's home URI as a string. if HG is not configured, returns empty string

|  |  |
| :---: | :---- |
| Threat Level | Moderate |
| Permissions | `${OSSL\|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// Example of osGetGridHomeUri()
//
default
{
  state_entry()
  {
     llSay(0, "Grid Home Uri= "+osGetGridHomeURI());
   }
}
```

## Notes
This function was added in 0.7.3-post-fixes

---
