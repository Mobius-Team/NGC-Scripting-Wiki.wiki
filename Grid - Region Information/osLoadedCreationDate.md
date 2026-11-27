# [Function](functions): [[string]] osLoadedCreationDate();
* This function returns a string containing the date that a sim was first created.  An example of the string returned is "Monday, December 07, 2009".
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
// osLoadedCreationDate Script Exemple
// Author: djphil
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Touch to see osLoadedCreationDate usage.");
    }

    touch_start(integer number)
    {
        string CreationDate = osLoadedCreationDate();
        
        if (CreationDate == "")
        {
            llSay(PUBLIC_CHANNEL, "The region hasn't been created by oar import, or the region uses SQLite for region database.");
        }

        else
        {
            llSay(PUBLIC_CHANNEL, "The first creation date is " + CreationDate);
        }
    }
}
```

## See Also
### Functions
   * [[osLoadedCreationTime]]
   * [[osLoadedCreationID]]

---
