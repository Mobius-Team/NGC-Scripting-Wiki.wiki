# [Function](functions): [[string]] osGetGridGatekeeperURI();
Returns the current grid's Gatekeeper URI as a string. If HG is not configured, returns empty string.

|  |  |
| :---: | :---- |
| Threat Level | Moderate |
| Permissions | `${OSSL\|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// Example of osGetGridGatekeeperUri()
//
default
{
  state_entry()
  {
     llSay(0, "Grid Gatekeeper Uri= "+osGetGridGatekeeperURI());
   }
}
```

## Notes
This function was added in 0.7.4-post-fixes

---
