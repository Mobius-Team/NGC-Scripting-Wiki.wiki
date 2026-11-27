# [Function](functions): [[string]] osLoadedCreationTime();
* This function returns a string containing the time that a sim was first created.  An example of the string returned is "2:06:48 AM". 
* It will return empty string if the region hasn't been created by oar import, or the region uses SQLite for region database.

### See Also

* [[osLoadedCreationDate]]
* [[osLoadedCreationTime]]
* [[osLoadedCreationID]]

|  |  |
| :---: | :---- |
| Threat Level | Low |
| Permissions | `${OSSL\|osslParcelOG}ESTATE_MANAGER,ESTATE_OWNER` |
| Extra Delay | 0 seconds |

## Examples
### Example 1
```LSL
//
// osLoadedCreationTime Script Exemple
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osLoadedCreationTime usage.");
    }

    touch_start(integer number)
    {
        string CreationTime = osLoadedCreationTime();
        
        if (CreationTime == "")
        {
            llSay(PUBLIC_CHANNEL, "The region hasn't been created by oar import, or the region uses SQLite for region database.");
        }

        else
        {
            llSay(PUBLIC_CHANNEL, "The first creation time is " + CreationTime);
        }
    }
}
```

## See Also
### Functions
   * [[osLoadedCreationDate]]
   * [[osLoadedCreationID]]

---
