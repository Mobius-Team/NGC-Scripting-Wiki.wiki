# [Function](functions): [[key]] osGetLastChangedEventKey();
### See Also

* [[osGetInventoryName]]
* [[osGetInventoryDesc]]
* [[osGetInventoryItemKey]]
* [[osGetInventoryLastOwner]]
* [[osGetLastChangedEventKey]]

|  |  |
| :---: | :---- |
| Threat Level | This function does not do a threat level check |
| Permissions | Use of this function is always allowed by default |
| Extra Delay | 0 seconds |

## Examples
### Example 1
To test this example script, you must set the object and script to "Anyone: Copy".

Another user can then copy the object to their inventory, rezz it and test it.

In this way, this user becomes the new owner of the object without modification rights (no-mod).

```LSL
//
// osGetLastChangedEventKey Script Exemple
// Author: Ubit
//

default
{
    state_entry()
    {
        llSay(PUBLIC_CHANNEL, "Drop a item to this primitive's inventory to see osGetLastChangedEventKey usage.");
        llAllowInventoryDrop(TRUE);
    }

    changed(integer change)
    {
        if (change & CHANGED_INVENTORY)         
        {
            llSay(PUBLIC_CHANNEL, "The inventory has changed ...");
        }

        if (change & CHANGED_ALLOWED_DROP)
        {
            llSay(PUBLIC_CHANNEL, "An item has been dropped in this primitive's inventory");

            key id = osGetLastChangedEventKey();

            if (id != "")
            {
                key who = osGetInventoryLastOwner(id);
                llSay(PUBLIC_CHANNEL, "I got inventory dropped item " + (string)id);
                llSay(PUBLIC_CHANNEL, "Item dropped by "+ (string)who + " (" + llKey2Name(who) + ")");
                llSay(PUBLIC_CHANNEL, "The item name is " + osGetInventoryName(id));
                llSay(PUBLIC_CHANNEL, "The item description is " + osGetInventoryDesc(id));
            }

            else
            {
                llSay(PUBLIC_CHANNEL, "This item id is empty ...");
            }
        }
    }
}
```

## Notes
This function was added in 0.9.1.0, February, 22 2019

## See Also
### Functions
   * [[osGetInventoryName]]
   * [[osGetInventoryDesc]]
   * [[osGetInventoryItemKey]]
   * [[osGetInventoryLastOwner]]

---
